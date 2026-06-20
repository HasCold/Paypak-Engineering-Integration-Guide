# PayPak (1LINK) Integration — Engineering Guide & Design

## 1. Goal & scope

**Goal:** integrate the **PayPak card scheme** into Safepay so merchants can accept PayPak (and
locally-routed domestic) cards through Safepay's existing Checkout and Quicklink products — primarily
**eCommerce/online card purchases**, with the supporting **void, refund, and reversal** operations.

**What PayPak is.** PayPak is **Pakistan's domestic card scheme** — the local equivalent of
Visa / Mastercard / UnionPay, for cards issued and used inside Pakistan. It is owned and operated by
**1LINK (Pvt) Limited**, Pakistan's largest interbank switch (bank-consortium owned, regulated by the
State Bank of Pakistan). 1LINK also runs 1IBFT, ATM switching, and local routing of international
cards. We connect to the **1LINK switch** to acquire PayPak transactions.

PayPak follows the traditional card payment scheme model. While some business concepts (transaction flow, participants, settlement lifecycle) are similar to other payment integrations, the technical protocol layer is different and is based on ISO 8583 messaging.

| Concern          | PayPak / 1LINK                                             |
| ---------------- | ---------------------------------------------------------- |
| Standard         | ISO **8583:1987** (binary card messaging)                  |
| Transport        | Persistent **TCP socket**                                  |
| Message format   | **Bitmap + numbered Data Elements (DE-1…DE-128)**          |
| Framing          | 2-byte **MLI** length prefix                               |
| Connection model | **Long-lived connection** with sign-on and echo keep-alive |
| Payment model    | **Card scheme flow:** acquirer → 1LINK → issuer            |


---

## 2. How Safepay Integrates with PayPak

PayPak is a **new
acquiring rail in the backend**, selected by the card's **BIN** (the first 6–8 digits of the card
number, which identify the issuing bank and scheme).

```
User ──▶ Checkout / Quicklink   
              │ enters card number
              ▼
       Safepay Core / Router
              │  inspect the BIN → which scheme?
              │
              ├── PayPak BIN ──▶ NEW PayPak rail
              │                    paypak-adapter ──▶ paypak-link ──▶ 1LINK switch ──▶ Issuer                   
              │
              └── other scheme BIN ──▶ that scheme's existing rail
```

A user paying with a PayPak card sees the same checkout page. Internally, Safepay detects the
PayPak BIN and routes the payment to the PayPak rail, where `paypak-adapter` builds an **ISO 8583
`0200`** and `paypak-link` sends it to 1LINK over the persistent TCP socket.

The one user-visible difference is **cardholder authentication**: PayPak eCommerce has an OTP/3DS
step, and its result rides in **DE-61** of the `0200`.


---

## 3. ISO 8583 — the message anatomy

Everything PayPak sends or receives is a single
**ISO 8583 message**, and every message is built from the same four parts, in this order:

```
ONE ISO 8583 message  =   MLI  +  MTI  +  Bitmap(s)  +  Data Elements
                          └─┬─┘   └─┬┘   └───┬────┘    └─────┬──────┘
                         framing  what     which          the
                         (length) kind     fields        actual
                                  of msg    present       values
```

| Part | What it is | Its job |
|---|---|---|
| **MLI** | 2 binary bytes | how *long* the message is (frames it on the TCP stream) |
| **MTI** | 4 ASCII digits | what *kind* of message (`0200` request, `0210` response, …) |
| **Bitmap** | 8 or 16 binary bytes | *which* data elements are present |
| **Data Elements (DE)** | the field values | the actual *data* (PAN, amount, …) |

> **What is the unit of communication?** The communication unit is the **ISO 8583 message**. The MTI,
> bitmap, and data elements are not alternatives — they are the constituent parts of a single message.
> In terms of encoding, an ISO 8583 message is a **binary byte stream**: the MLI and bitmap are binary,
> the data-element values are ASCII-encoded text, and a small number of fields are binary. For comparison, Raast uses ISO 20022 (XML over HTTP), whereas PayPak uses ISO 8583
> (a binary message over a persistent TCP socket).

### 3.1 MLI — Message Length Identifier (1LINK spec S8)

TCP is a continuous byte stream with no message boundaries. The MLI is a **2-byte length prefix** that
tells the receiver how many bytes the next message occupies, so it can be split out ("framed").

- It is **binary** (the one exception to "everything is ASCII").
- It is a **big-endian unsigned 16-bit integer**. The spec writes it as:
  `First byte = length ÷ 256`, `Second byte = length mod 256`. To read back: `length = byte1×256 + byte2`.
- We divide/mod by **256 because one byte holds exactly 256 values (0–255)** — splitting a number
  across two bytes is base-256 arithmetic. The high byte counts "how many 256s," the low byte holds
  the remainder. No other base uses each byte fully without overflowing it.
- **The MLI counts the message body only — not the 2 MLI bytes themselves** (classic off-by-2 trap).

```
Message body length = 204 bytes
First  byte = 204 ÷ 256  = 0    → 0x00
Second byte = 204 mod 256 = 204 → 0xCC
On the wire:  00 CC <204 bytes...>     (206 bytes total on the wire)
```
```
On the wire:   00 CC   <──────── 204 bytes ────────>
               └─┬──┘   └────────────┬─────────────┘
              MLI = 2 bytes      message body = 204 bytes
              (the length         (MTI + bitmap + all DEs)
               prefix itself)

Total physically transmitted = 2 + 204 = 206 bytes
```

Receiver always: read 2 bytes → compute N → read exactly N more bytes → that's one complete message.
(Use `io.ReadFull`, never a bare `Read`, because TCP can deliver partial chunks.)

### 3.2 MTI — Message Type Identifier (1LINK spec S9)

Four ASCII digits, always the first field after the MLI. It says what the message *is*. The ones in
Safepay's scope:

| MTI | Meaning |
|---|---|
| `0200` / `0210` | Financial transaction **request / response** (purchase, etc.) |
| `0220` / `0230` | Financial **advice / advice response** (refund, void) |
| `0420` / `0430` | **Reversal** advice / response |
| `0800` / `0810` | **Network management** request / response (sign-on, echo/keep-alive) |

### 3.3 Bitmaps — the "table of contents" (1LINK spec S4)

A message doesn't carry field labels. Instead, a **bitmap** announces which data elements are present,
and the receiver reads them in ascending order. Rules:

- Each bitmap is **64 bits = 8 bytes**. Bit *N* set to `1` means "DE-*N* is present in this message."
- **Primary bitmap** covers DE-1…DE-64. **Secondary bitmap** (optional) covers DE-65…DE-128.
- **The condition for a secondary bitmap:** **bit 1 of the primary bitmap** is the flag. If any field
  above 64 is present, bit 1 = `1` and an 8-byte secondary bitmap is inserted immediately after the
  primary one. If all fields are ≤ 64, bit 1 = `0` and there is no secondary bitmap.
- 1LINK uses **at most two** bitmaps (primary + secondary).

### 3.4 Data Elements + encoding rules (1LINK spec S5 & S6)

Each DE has a **type** and a **length**, written like `n-12` or `an…30, LLVAR`:

- Type: `a` alpha, `n` numeric, `s` special, `an`/`ans` combinations, `b` binary, `z` track data.
- Length: `n-6` = fixed 6; `n…6` = variable up to 6; `LLVAR` = 2-digit ASCII length prefix (max 99);
  `LLLVAR` = 3-digit ASCII length prefix (max 999).

**The physical layout rules (S6) — get these exact or 1LINK rejects the message:**

| Field kind | Justify | Pad char | Pad side |
|---|---|---|---|
| **Amount** (numeric) | right | `0` | left |
| Certain rate-type numerics | left | `0` | right |
| **Everything else** (alpha/alnum) | left | space (`0x20`) | right |
| **LLVAR/LLLVAR length prefix** | ASCII digits, right-justified, leading zeros | — | — |

Everything non-binary is **ASCII** (e.g. amount `100` is the bytes `'1','0','0'`, not the integer 100).

---

## 4. A real transaction, byte by byte (worked example)

This is the single most useful thing to internalize — one concrete purchase, all the way to the wire.
It uses the **mandatory fields from the eCommerce table (1LINK spec S13.20)** — a representative
subset; a real certification message adds a few more (DE-50, DE-55, etc.), but these show every
mechanism.

**Scenario:** a customer buys for **Rs 1,500.00** with a PayPak card on a Safepay checkout page, on
**18 June, 14:30:05**.

### 4.1 Field values (apply the S5/S6 rules)

| DE | Field | Type | Encoded value |
|---|---|---|---|
| — | MTI | n-4 | `0200` |
| 2 | PAN | n…19 **LLVAR** | `16` + `2205123456789012` |
| 3 | Processing Code (purchase) | n-6 | `000000` |
| 4 | Amount (Rs 1500.00 → minor units) | n-12 | `000000150000` (right-justified, leading zeros) |
| 7 | Transmission Date/Time (MMDDhhmmss) | n-10 | `0618143005` |
| 11 | STAN | n-6 | `001234` |
| 12 | Time, Local (hhmmss) | n-6 | `143005` |
| 13 | Date, Local (MMDD) | n-4 | `0618` |
| 18 | Merchant Type (MCC) | n-4 | `5999` |
| 22 | POS Entry Mode (eCommerce) | n-3 | `010` |
| 24 | Network Institution ID | n-3 | `001` |
| 32 | Acquiring Institution ID | n…11 **LLVAR** | `05` + `12345` |
| 37 | Retrieval Reference Number (RRN) | an-12 | `416914123456` |
| 41 | Terminal ID | ans-8 | `SAFE0001` |
| 42 | Merchant ID | ans-15 | `MERCHANT0000123` |
| 43 | Card Acceptor Name/Location | ans-40 | `ACME STORE KARACHI PK` + 19 trailing spaces |
| 49 | Currency Code (PKR) | n-3 | `586` |
| 61 | Cardholder Auth Info (3DS) | an…999 **LLLVAR** | `032` + `A1B2C3D4E5F6A7B8C9D0E1F2A3B4C5D6` |

Every rule is visible: amount right-justified with leading zeros (DE-4), text left-justified with
trailing spaces (DE-43), LLVAR 2-digit prefix (DE-2, DE-32), LLLVAR 3-digit prefix (DE-61).

### 4.2 Build the bitmap

DEs present: **2, 3, 4, 7, 11, 12, 13, 18, 22, 24, 32, 37, 41, 42, 43, 49, 61** — all ≤ 64, so only a
**primary bitmap** is needed and **bit 1 = 0** (no secondary). Set bit *N* = 1 for each present DE,
then group the 64 bits into 8 bytes:

```
Bit:    1  2  3  4  5  6  7  8     ← bit position = DE number
        0  1  1  1  0  0  1  0     byte1 = 0x72   (bits 2,3,4,7)
Bit:    9 10 11 12 13 14 15 16
        0  0  1  1  1  0  0  0     byte2 = 0x38   (bits 11,12,13)
Bit:   17 18 19 20 21 22 23 24
        0  1  0  0  0  1  0  1     byte3 = 0x45   (bits 18,22,24)
Bit:   25 26 27 28 29 30 31 32
        0  0  0  0  0  0  0  1     byte4 = 0x01   (bit 32)
Bit:   33 34 35 36 37 38 39 40
        0  0  0  0  1  0  0  0     byte5 = 0x08   (bit 37)
Bit:   41 42 43 44 45 46 47 48
        1  1  1  0  0  0  0  0     byte6 = 0xE0   (bits 41,42,43)
Bit:   49 50 51 52 53 54 55 56
        1  0  0  0  0  0  0  0     byte7 = 0x80   (bit 49)
Bit:   57 58 59 60 61 62 63 64
        0  0  0  0  1  0  0  0     byte8 = 0x08   (bit 61)
```

**Primary bitmap = `72 38 45 01 08 E0 80 08`** (8 binary bytes). 1LINK reads this first and now knows
exactly which DEs follow, and in what order.

> Secondary-bitmap condition in action: if we added DE-102 (Account ID, >64), **bit 1 would flip to 1**
> and a second 8-byte bitmap (covering DE-65…128) would be inserted right after this one.

### 4.3 Assemble + frame with MLI

Layout is **MTI → bitmap → DEs in ascending order**:

```
0200                                    ← MTI (4 ASCII bytes: 30 32 30 30)
72 38 45 01 08 E0 80 08                 ← primary bitmap (8 binary bytes)
16 2205123456789012                     ← DE-2  (LLVAR: "16" + 16 digits)
000000                                  ← DE-3
000000150000                            ← DE-4
0618143005                              ← DE-7
001234                                  ← DE-11
143005                                  ← DE-12
0618                                    ← DE-13
5999                                    ← DE-18
010                                     ← DE-22
001                                     ← DE-24
05 12345                                ← DE-32 (LLVAR: "05" + 5 digits)
416914123456                            ← DE-37
SAFE0001                                ← DE-41
MERCHANT0000123                         ← DE-42
ACME STORE KARACHI PK·······19spaces··· ← DE-43 (padded to 40)
586                                     ← DE-49
032 A1B2C3D4E5F6A7B8C9D0E1F2A3B4C5D6    ← DE-61 (LLLVAR: "032" + 32 chars)
```

Total body = **204 bytes**. Prepend the MLI (204 → `00 CC`):

```
00 CC  0200 7238450108E08008 162205...  <the 204-byte message>  ...
└──┬─┘ └─────────────────────── 204 bytes ──────────────────────┘
  MLI (binary)
Total on the wire = 206 bytes (2 MLI + 204 body)
```

This is the exact packet `paypak-link` writes to the socket.

### 4.4 The response (0210)

1LINK routes to the issuer; the issuer approves and returns a `0210` that echoes the key fields and
**adds DE-38 and DE-39** (bits 38 and 39 now set in its bitmap):

```
MTI = 0210
... (echoed DE-2, 3, 4, 7, 11, 12, 13, 37 ...) ...
DE-38 Authorization ID Response (an-6) = "A1B2C3"   ← approval code
DE-39 Response Code (an-2)             = "00"       ← 00 = APPROVED
```

`paypak-link` reads the MLI, reads N bytes, parses the bitmap, extracts the DEs, and hands
`{DE-39:"00", DE-38:"A1B2C3"}` up to `paypak-adapter`, which marks the payment **AUTHORIZED**. If
DE-39 were `58` (timeout), the reversal flow (Part 6) triggers.

---

## 5. Transaction types in Safepay's scope

The transaction type is set by **DE-3 (Processing Code)** (1LINK spec S10.4). Of the full list, these
are the ones relevant to Safepay as an eCommerce card acquirer:

| DE-3 | Transaction | MTI | Spec S | Scope |
|---|---|---|---|---|
| `00` | **Purchase** (PayPak eCommerce 3-D Secure) | 0200/0210 | S13.20 | **Phase 1 — core** |
| `02` | **Void** eCommerce 3-D Secure | 0220/0230 | S13.27 | **Phase 1** |
| `20` | **Refund / Merchandise Return** | 0220/0230 | S13.22 | **Phase 1** |
| — | **Reversal** (technical undo) | 0420/0430 | S2.2–2.3 | **Phase 1 (mandatory)** |

### 5.1 The triad you must keep straight — reversal vs void vs refund

All three "give money back," but they are different mechanisms. The deciding question is always:
**has the day's batch settled?** Settlement = the end-of-day batch where 1LINK nets the day's
transactions and money actually moves between issuer and acquirer. Before that cutoff, an approved
purchase is only an **authorization/hold** — no money has moved.

```
                  Did the original purchase SETTLE yet?
                              │
              ┌───────────────┴────────────────┐
             NO (same day, not settled)        YES (already settled, money moved)
              │                                  │
   ┌──────────┴──────────┐                       ▼
 Was it a clean success?              ┌──────────────────────┐
   │                  │               │  REFUND (DE-3 = 20)   │
  NO/unknown         YES              │  0220/0230 advice     │
  (timeout/error)   (but cancel it)   │  NEW money movement   │
   │                  │               │  back to cardholder   │
   ▼                  ▼               │  days/weeks later OK   │
┌──────────┐    ┌──────────────┐      └──────────────────────┘
│ REVERSAL │    │ VOID         │
│ 0420/0430│    │ (DE-3 = 02)  │
│ system-  │    │ 0220/0230    │
│ driven,  │    │ merchant-    │
│ undo a   │    │ driven,      │
│ failed/  │    │ cancel a     │
│ in-flight│    │ successful   │
│ txn      │    │ auth before  │
│          │    │ settlement   │
└──────────┘    └──────────────┘
```

- **Reversal (0420):** *technical.* Original timed out / errored (DE-39=58). System-triggered,
  automatic, same-day. Driven by the SAF mechanism (Part 8). **Mandatory for certification.**
- **Void (DE-3 `02`):** *business, pre-settlement.* Cancel a successful auth before the batch
  settles. No new money moves; the hold is released. Merchant-triggered.
- **Refund (DE-3 `20`):** *business, post-settlement.* Money already moved; push it back as a brand-new
  opposite-direction transaction (0220 advice). Merchant-triggered, can be much later, supports
  partial amounts.

**How it surfaces to merchants:** they see **one action — "Refund."** `paypak-adapter` decides
internally whether to issue a **void** (original unsettled) or a **true refund** (original settled).
**Reversal** is never merchant-facing. This matches how the Visa/MC rail already behaves.

---

## 6. Combined flow diagram — purchase, reversal, refund, void

`AC` = Safepay (acquirer), `ISS` = issuer bank, `1LINK` = the switch.

```
                                  ┌───────────────────────────┐
   Customer ─ card ─▶ Checkout/Quicklink ─▶ Safepay Core ─ BIN=PayPak ─▶ paypak-adapter
                                                                              │
                                                                              ▼
                                                                        paypak-link
                                                                              │  ISO 8583 / TCP
                                                                              ▼
                                                                          1LINK ──▶ ISS

 ┌──────────────────────────────────────────────────────────────────────────────────────────┐
 │ (A) PURCHASE  (DE-3=00, MTI 0200/0210)            — real-time request/response             │
 │                                                                                            │
 │   AC ──1.0200──▶ 1LINK ──2.0200──▶ ISS                                                     │
 │   AC ◀─4.0210── 1LINK ◀─3.0210── ISS         DE-39="00" → AUTHORIZED                       │
 │                                              DE-39="58" (timeout) → go to (B)              │
 ├──────────────────────────────────────────────────────────────────────────────────────────┤
 │ (B) REVERSAL  (MTI 0420/0430)                     — system-driven, via SAF (Part 8)        │
 │     trigger: no 0210 within 58s, or DE-39=58                                               │
 │                                                                                            │
 │   AC ──5.0420──▶ 1LINK ──6.0420──▶ ISS                                                     │
 │   AC ◀─8.0430── 1LINK ◀─7.0430── ISS         retry until acknowledged (SAF counter)        │
 ├──────────────────────────────────────────────────────────────────────────────────────────┤
 │ (C) VOID  (DE-3=02, MTI 0220/0230)                — merchant "refund" on UNSETTLED txn      │
 │                                                                                            │
 │   AC ──1.0220──▶ 1LINK ──2.0220──▶ ISS                                                     │
 │   AC ◀─4.0230── 1LINK ◀─3.0230── ISS         advice (guaranteed delivery via SAF)          │
 ├──────────────────────────────────────────────────────────────────────────────────────────┤
 │ (D) REFUND  (DE-3=20, MTI 0220/0230)              — merchant "refund" on SETTLED txn        │
 │                                                                                            │
 │   AC ──1.0220──▶ 1LINK ──2.0220──▶ ISS                                                     │
 │   AC ◀─4.0230── 1LINK ◀─3.0230── ISS         new opposite-direction money movement         │
 └──────────────────────────────────────────────────────────────────────────────────────────┘

 Merchant-facing actions:  PAY (→A)  ·  REFUND (→ adapter picks C or D by settlement state)
 System-only action:       REVERSAL (→B), never exposed to merchants
```

**Reading notes:**
- Requests (`0200`) get a real-time approve/decline. **Advices** (`0220`) and **reversals** (`0420`)
  are "send-and-guarantee-delivery" — they go through the SAF mechanism so they survive timeouts and
  restarts.
- Void and refund are the *same message pair* (`0220/0230`) and differ only by **DE-3** and by which
  state the original transaction is in.

---

## 7. The architecture — the "Two-Tier Acquiring Adapter"

### 7.1 Pattern

It is based on **Hexagonal (Ports & Adapters)**, using an adapter layer to separate Safepay’s internal domain from the external PayPak (1LINK) system.

- **Tier 1 — `paypak-adapter`**  acts as the integration and orchestration layer. It converts Safepay’s internal payment format into PayPak/1LINK ISO 8583 messages and handles the full transaction flow. It manages payment state and business logic so the core system does not deal with protocol-level details.
- **Tier 2 — `paypak-link`** is the **Protocol Gateway**: it owns the one persistent sockets
  to 1LINK and speaks raw ISO 8583. It is the only component that directly interacts with the network socket.

PayPak's protocol is **synchronous request/response over a single persistent socket**: we send a
`0200` and the matching `0210` returns on the same connection (matched by STAN/RRN, typically within
58s). Because the response comes back inline, `paypak-adapter` can simply call `paypak-link`.

The *one* genuinely asynchronous concern — durable retry of reversals and advices (SAF) — does **not**
need its own service either; it runs as a **background goroutine inside `paypak-adapter`** (Part 8).

### 7.3 Diagram and responsibilities

```
┌──────────┐  card details   ┌──────────────────────────┐
│ Customer │ ──────────────▶ │  Checkout / Quicklink     │  
└──────────┘                 └────────────┬─────────────┘
                                          ▼
                              ┌──────────────────────────┐
                              │  Safepay Core / Router    │   BIN = PayPak?
                              └────────────┬─────────────┘
                                           ▼
   ┌────────────────────────────────────────────────────────────────────────────┐
   │  TIER 1 — paypak-adapter   (business logic + state; horizontally scalable)   │
   │    • orchestrates purchase / void / refund / reversal                        │
   │    • builds the DE field set; maps DE-39 → internal status                   │
   │    • persists payment state; decides void-vs-refund by settlement state      │
   │    • ★ hosts the SAF background goroutine (durable reversal/advice retry)    │
   │    • emits events →  webhook                                                 │
   └────────────────────────────┬───────────────────────────────────────────────┘
                                 │ gRPC  (blocking call ≈ synchronous, with timeout)
                                 ▼
   ┌────────────────────────────────────────────────────────────────────────────┐
   │  TIER 2 — paypak-link                                                         |
   │    • owns the persistent TCP socket to 1LINK                                  │
   │    • sign-on (0800) + echo / keep-alive                                       │
   │    • ISO 8583 pack/unpack, MLI framing, bitmap handling (pkg/paypak-go)       │
   │    • STAN allocation + request↔response matching (transaction key)            │
   └────────────────────────────┬───────────────────────────────────────────────┘
                                 │ ISO 8583 / TCP
                              1LINK switch ──▶ Issuer
```

## Why `paypak-link` is a separate tier

- 1LINK communication is **connection-bound (stateful per TCP session)**.
- **Sign-on is performed per connection**, not per request.
- **STAN (System Trace Audit Number)** is maintained per connection to uniquely identify transactions.
- Each request/response pair is completed on the **same TCP socket**.

- Because of this, the TCP connection cannot be opened dynamically by business pods  
  → It must be owned by a dedicated component.

- **`paypak-link` owns all TCP connections to 1LINK**
  - Maintains persistent ISO 8583 sessions
  - Handles socket-level communication and message exchange
  - Ensures responses are correctly matched to waiting requests

- **`paypak-adapter` remains independent of network concerns**
  - Focuses on business orchestration and payment state
  - Calls `paypak-link` for all external communication

- **Scaling model**
  - Each `paypak-link` pod manages its own connection(s)
  - Each pod maintains its own STAN sequence
  - Replica count is configured based on the number of authorized 1LINK connections

### 7.4 Deployment topology on EKS

This section is the operational heart of the design. It resolves how the two tiers
scale on Kubernetes, how STAN/RRN behave across multiple connections, and what happens to an in-flight
transaction when a `paypak-link` pod restarts.

#### 7.4.1 The two tiers scale differently (because they hold different state)

```
  paypak-adapter  —  Deployment + HPA ✅  (N pods, state in DB)
        │ gRPC Send(message)  — round-robin across link pods
        ▼
  paypak-link  —  StatefulSet, FIXED replicas (NO HPA = connections 1LINK authorizes)
        ├─ pod-0  (own sign-on + own STAN counter)
        ├─ pod-1  (own sign-on + own STAN counter)
        └─ pod-2  (own sign-on + own STAN counter)
        ▼
  1LINK switch
```

- **`paypak-adapter` — autoscale freely (Deployment + HPA).** Its durable state (payment status,
  settlement state, the SAF queue) lives in the **database**, never in the pod. So any pod can serve
  any request, and you add pods as load grows.
- **`paypak-link` — fixed replica count, NO HPA (StatefulSet).** It owns **connection-affine state**
  (a live socket, a sign-on, a STAN sequence). The replica count is a **deliberate operational value
  equal to the number of connections 1LINK authorizes** — not something an autoscaler decides.

> **Why no HPA on `paypak-link`:** an HPA scales on CPU/memory — the wrong signal for a connection-bound
> service. It could spin up pods that open connections **beyond 1LINK's authorized limit**, or tear down
> a pod **mid-transaction**. The connection count is a contract with 1LINK, so it is set explicitly.

#### 7.4.2 STAN is per-connection; RRN is global (multi-pod view)

Each `paypak-link` pod owns **one connection** and runs **its own independent STAN counter**. STAN
values can therefore **repeat across pods** — that is fine, because STAN only has to be unique *within
one connection*. **RRN is the globally-unique key** that distinguishes every transaction system-wide.

```
   paypak-adapter (N pods, each payment gets a GLOBALLY-UNIQUE RRN)
        │ Send(payment, RRN)                 │ Send(payment, RRN)
        ▼                                     ▼
 ┌──────────────────────┐            ┌──────────────────────┐
 │ paypak-link pod-0    │            │ paypak-link pod-1    │
 │ connection A         │            │ connection B         │
 │  STAN 000001 + RRN AAA111         │  STAN 000001 + RRN BBB111   ← SAME STAN, different RRN
 │  STAN 000002 + RRN AAA112         │  STAN 000002 + RRN BBB112   ← SAME STAN, different RRN
 └──────────┬───────────┘            └──────────┬───────────┘
            │ socket A                          │ socket B
            ▼                                    ▼
         1LINK  ◀── distinguishes by (a) which socket it arrived on,
                    and (b) the globally-unique RRN inside the message
```

- **Why same STAN on two pods is safe:** the two messages arrive on **two different sockets** (separate
  sessions), and their **RRNs differ**. 1LINK never compares pod-0's STAN against pod-1's STAN.
- **Response affinity is automatic:** one `Send` gRPC call is handled **end-to-end inside one pod**
  (allocate STAN → write to its socket → wait on its in-memory in-flight map → receive the `0210` on
  its socket → return). So the response always comes back to the exact pod (and goroutine) waiting for
  it. The in-flight map is **local to each pod and never shared**.

**The one rule that must hold across pods:**

| Identifier | Scope | Implementation |
|---|---|---|
| **STAN** (DE-11) | unique **per connection** only | in-memory counter per pod; **reset on restart is fine** (persistence optional) |
| **RRN** (DE-37) | **globally unique** across all pods, forever | generate from a global source (e.g. date + sequence + pod ordinal) |

> **Why STAN persistence is optional:** 1LINK's duplicate check uses the full transaction key
> (PAN + date/time + **STAN** + **RRN**, S7). Because **RRN is always globally unique**, the whole key
> is always unique regardless of the STAN value — so reusing STAN `000001` after a restart never causes
> a false duplicate. STAN only needs to be unique among the transactions *currently in-flight on one
> live connection*, which an in-memory counter satisfies. Persist it only if you want a strictly
> monotonic audit trail.

#### 7.4.3 Pod restart + SAF reversal — the connection-independence walk-through

This is the scenario we can worry about: a transaction goes out, the pod crashes, a **new** connection
comes up — how does the reversal reach the **same** original transaction? Answer: **the reversal is a
new message on the current live connection that carries the original transaction's identity inside it.**
It never reuses the dead connection.

```
 ① Original on Connection A (pod-0):
     0200   STAN=000005   RRN=AAA111   PAN, amount
     adapter persists →  { rrn: AAA111, orig_stan: 000005, orig_datetime: 0618143005, status: SENT }
        │
        ✗ crash / timeout — no 0210 — Connection A dies
        │
 ② adapter's SAF worker enqueues a durable task:  "reverse RRN=AAA111"   (lives in the DB)
        │
 ③ pod-0 restarts → Connection A' (fresh sign-on; its STAN counter restarts at 000001)
        │
 ④ SAF worker builds a NEW reversal and sends it on whatever connection is alive now:
     0420
       DE-11 (STAN) = 000001   ← NEW STAN from the CURRENT live connection (matches the 0430)
       DE-37 (RRN)  = AAA111   ← SAME RRN as the original
       DE-90 (orig) = { orig MTI 0200, orig STAN 000005, orig datetime 0618143005 }
        │
        ▼
 ⑤ 1LINK reads RRN=AAA111 + DE-90 → locates the original 0200 → reverses it
     → returns 0430 on the current connection (matched by the reversal's own STAN 000001)
```

**The two STANs — the key to the whole thing:**

| STAN | Value | Job | Carried in |
|---|---|---|---|
| Reversal's **own** STAN | `000001` (from the *current* live connection) | Match the `0430` response **now** | DE-11 of the reversal |
| **Original** transaction's STAN | `000005` (from the old dead connection) | Tell 1LINK **which** transaction to reverse | inside **DE-90** of the reversal |

So the dead connection is irrelevant: the original STAN simply **rides inside the reversal as a
reference (DE-90)**, while the reversal itself uses a fresh STAN on the live connection. 1LINK matches
the reversal to the original by **RRN + DE-90 — transaction identity, not socket.** This connection-
independence is exactly why the mechanism is called **Store-and-Forward**, and why a SAF reversal may
be sent from **any** live pod, not necessarily the one that sent the original.

> **Note — purchase timeout ≠ resend the purchase.** A timed-out `0200` is **reversed** (a `0420`), not
> re-sent (re-sending could double-charge). Re-sending the *same* message with the *same* STAN+RRN
> happens only for **advices** (refund/void `0220`) and **reversal repeats** (`0421`), where 1LINK's
> duplicate detection on the unchanged key is precisely the desired behaviour.

#### 7.4.4 What survives a restart (state durability summary)

| State | Where it lives | Survives `paypak-link` restart? |
|---|---|---|
| Payment status, settlement state | Database (adapter tier) | ✅ Yes |
| SAF queue (reversal/advice retries) | Database (adapter tier) | ✅ Yes |
| RRN of every transaction | Database (adapter tier) | ✅ Yes |
| Live TCP socket + sign-on | `paypak-link` pod (memory) | ❌ Re-established on reconnect |
| In-flight registry (awaiting `0210`) | `paypak-link` pod (memory) | ❌ Transient; lost on crash |
| STAN counter | `paypak-link` pod (memory) | ❌ Resets — and that's fine (see 7.4.2) |

#### 7.4.5 The single open question for 1LINK

**How many simultaneous connections will 1LINK authorize for Safepay?** That one number sets
`paypak-link`'s `StatefulSet` replica count (`replicas = authorized connections`). Everything else in
this section holds whether that number is 1 or many.


---

## 8. The SAF mechanism — durable retries in a background goroutine

**SAF = Store-and-Forward.** The 1LINK spec (S2.2, S2.3) requires that **reversals and advices be
retried until acknowledged**, and explicitly states *"Acquirer will also maintain the SAF mechanism at
their system."* 

### 8.1 The store: a database-backed queue

```
table saf_queue (
  id              uuid primary key,
  kind            enum('reversal','void_advice','refund_advice'),
  original_txn_id uuid,                 -- the payment this relates to
  iso_message     bytea,               -- the fully-built message to (re)send
  txn_key         varchar,             -- DE-2+DE-7+DE-11+DE-37 (matching key)
  state           enum('pending','in_flight','acknowledged','exhausted'),
  attempts        int default 0,
  max_attempts    int,                 -- the "SAF counter"
  next_attempt_at timestamptz,         -- backoff schedule
  created_at      timestamptz,
  updated_at      timestamptz
)
```

### 8.2 The worker: one background goroutine in `paypak-adapter`

A single long-lived goroutine wakes on a ticker, claims due rows atomically (so multiple adapter pods
don't double-send), sends each via `paypak-link`, and updates state. Acknowledged → done; no ack →
reschedule with backoff; counter exhausted → park for ops alerting.

```go
// started once when paypak-adapter boots
func (s *SAFWorker) Run(ctx context.Context) {
    ticker := time.NewTicker(2 * time.Second)
    defer ticker.Stop()
    for {
        select {
        case <-ctx.Done():
            return                               // graceful shutdown
        case <-ticker.C:
            s.processDueItems(ctx)
        }
    }
}

func (s *SAFWorker) processDueItems(ctx context.Context) {
    // claim atomically so N pods never grab the same row
    //   UPDATE saf_queue SET state='in_flight'
    //   WHERE state='pending' AND next_attempt_at <= now()
    //   ORDER BY next_attempt_at LIMIT 50 FOR UPDATE SKIP LOCKED RETURNING
    items := s.repo.ClaimDueSAFItems(ctx, 50)

    for _, it := range items {
        resp, err := s.link.Send(ctx, it.ISOMessage)   // → paypak-link → 1LINK

        switch {
        case err == nil && resp.ResponseCode() == "00":      // 0430/0230 acknowledged
            s.repo.MarkAcknowledged(ctx, it.ID)

        case it.Attempts+1 >= it.MaxAttempts:                // SAF counter exhausted
            s.repo.MarkExhausted(ctx, it.ID)                

        default:                                             // no ack → retry later
            backoff := time.Duration(it.Attempts+1) * 30 * time.Second
            s.repo.Reschedule(ctx, it.ID, it.Attempts+1, backoff)
        }
    }
}
```

### 8.3 How the flows enqueue into SAF

```
Purchase 0200 sent ──▶ no 0210 in 58s OR DE-39=58
        │
        ▼
   enqueue {kind:'reversal'} into saf_queue   (state=pending)
        │
        ▼
   SAF goroutine picks it up ──▶ paypak-link sends 0420 ──▶ 1LINK
        │                                                    │
        ◀──────────────── 0430 acknowledged ─────────────────┘ → state=acknowledged
        │ (no ack) ──▶ reschedule with backoff, attempts++ ──▶ until max_attempts → exhausted

Refund / Void are advices (0220): the adapter writes the built 0220 into saf_queue too,
so delivery is guaranteed the same way (retry until 0230 acknowledged).
```

**Key properties:**
- **Durable:** lives in the DB, so a crash/restart loses nothing — the goroutine resumes on boot.
- **At-least-once with idempotency:** retries reuse the **same STAN/RRN** so 1LINK can de-duplicate
  (per the S7 transaction key). Never allocate a fresh STAN on a SAF retry.
- **Bounded:** `max_attempts` is the SAF counter; on exhaustion we stop and alert ops rather than
  retry forever.
- **Single-owner-safe:** atomic claim (`FOR UPDATE SKIP LOCKED`) lets `paypak-adapter` scale while the
  worker stays correct.

---

## 9. Connection lifecycle — sign-on, echo, STAN/RRN, matching

`paypak-link` owns the persistent socket and must manage its lifecycle (1LINK spec S9, S7):

- **Sign-on:** on connect, send `0800` network-management request; expect `0810`. The link is not
  usable for financial traffic until signed on.
- **Echo / keep-alive:** send periodic `0800` echo to hold the connection open and detect dead links;
  reconnect + re-sign-on on failure (with backoff).
- **STAN (DE-11):** a monotonic 6-digit System Trace Audit Number, allocated per connection, persisted
  so it doesn't collide after a restart.
- **RRN (DE-37):** Retrieval Reference Number identifying the transaction across its lifetime
  (request, reversal, refund all reference it).
- **Request↔response matching:** an incoming `0210/0230/0430` is matched back to the waiting caller by
  the **transaction key = DE-2 + DE-7 + DE-11 + DE-37** (S7). `paypak-link` keeps an in-flight
  registry keyed on this, with a per-transaction timeout (default **58s**; **Title Fetch 15s**).

---

## 10. Glossary

| Term | Meaning |
|---|---|
| **1LINK** | Pakistan's largest interbank switch; operator of PayPak. We connect to it. |
| **PayPak** | Pakistan's domestic card scheme (local Visa/Mastercard equivalent). |
| **Acquirer (AC)** | The party serving the merchant — **Safepay's role**. |
| **Issuer (ISS)** | The bank that issued the cardholder's card. |
| **ISO 8583** | The card-messaging standard PayPak uses (binary, over TCP). |
| **MLI** | Message Length Identifier — 2-byte binary length prefix for framing. |
| **MTI** | Message Type Identifier — 4 ASCII digits (`0200`, `0210`, …). |
| **Bitmap** | 8/16-byte map; bit *N* set = DE-*N* present. Bit 1 = secondary-bitmap flag. |
| **DE** | Data Element — a numbered field (DE-1…DE-128). |
| **BIN** | Bank Identification Number — first 6–8 digits of the PAN; used for routing. |
| **PAN** | Primary Account Number — the card number (DE-2). |
| **STAN** | System Trace Audit Number (DE-11) — per-connection trace id. |
| **RRN** | Retrieval Reference Number (DE-37) — transaction reference across its lifetime. |
| **MCC** | Merchant Category Code (DE-18). |
| **DE-39** | Response Code — `00` approved, `58` timeout, etc. |
| **SAF** | Store-and-Forward — durable retry of reversals/advices until acknowledged. |
| **HSM / ZPK / ZMK** | Hardware Security Module and its working/master keys for PIN/MAC. |
| **Settlement** | End-of-day batch where money actually moves between issuer and acquirer. |
| **Reversal / Void / Refund** | Technical undo / pre-settlement cancel / post-settlement return. |
| **paypak-adapter** | Tier-1 service: business orchestration + SAF worker (Anti-Corruption Layer). |
| **paypak-link** | Tier-2 singleton service: owns the 1LINK socket; speaks ISO 8583. |

---
