# PayPak (1LINK) Card-Scheme Integration

This document describes the design for adding **PayPak** — a domestic card scheme acquired over **ISO 8583** against the **1LINK** switch — as a new payment intent (`I_PAYPAK`) in Safepay. It reuses the existing `trojan-order` / `go-pay` orchestration and introduces a new downstream service, **`safepay-paypak`** (the structural twin of `trojan-hypersource`), which owns the ISO 8583 conversation with 1LINK.

## Table of Contents

- [Background: Existing Cybersource Flow](#background-existing-cybersource-flow)
- [1. PayPak Integration Architecture](#1-paypak-integration-architecture)
- [2. Integration with Existing System](#2-integration-with-existing-system)
- [3. ISO 8583 Message Transformation & Mapping Design](#3-iso-8583-message-transformation--mapping-design)
- [4. Connection Lifecycle — moov-io/iso8583-connection](#4-connection-lifecycle--moov-ioiso8583-connection)
- [5. Schema Design & Data Modelling](#5-schema-design--data-modelling)
- [6. API Contracts — safepay-paypak Internal API](#6-api-contracts--safepay-paypak-internal-api)

---

## Background: Existing Cybersource Flow

Safepay already acquires card payments through Cybersource via the chain:

```
Checkout
   ↓  POST /payments/v3/  {amount, currency, intent=CYBERSOURCE, mode, entry_mode}
trojan-order  (auth → decode → service.Setup)
   ↓  setCapabilities → A_CAPABILITIES_CYBERSOURCE
go-pay
   ↓  HTTP GET /hypersource/v1/payments/schemes
trojan-hypersource  (is merchant enabled?)
   ↓  enabled=true
go-pay  (stamp next_action = PAYER_AUTH_SETUP)
   ↓  finalizers (F_MANAGER → save tracker)
Checkout  (gets tracker token + next action)
```

PayPak follows the same orchestration pattern, with `safepay-paypak` in place of `trojan-hypersource`.

---

## 1. PayPak Integration Architecture

`safepay-paypak` mirrors the hypersource layering (transport → endpoint → service → app → DB) and adds `pkg/paypak-go` (ISO 8583 codec + connection).

```
trojan-order  (HTTP routes, tracker, auth)        ← reused, +intent registration
   ↓  in-process call
go-pay        (intent + actions)                  ← +I_PAYPAK actions, +APIRouter client
   ↓  HTTP  (paypak-adapter client, like the hypersource client)
safepay-paypak  (NEW service)
     ├─ transport / endpoint / service / app
     ├─ merchant lookup (institution/terminal IDs)
     ├─ pkg/paypak-go   (ISO 8583 codec + connection)
     └─ SAF worker (durable reversal)
   ↓  ISO 8583 / TCP (persistent, signed-on)
1LINK switch
   ↓
Issuer bank
```

---

## 2. Integration with Existing System

### Goals

- Add payment intent: `I_PAYPAK` (reuse existing trojan-order routes)
- Stand up `paypak-adapter`
- Support: **purchase, void, refund, reversal** (reversal is system-driven)
- ISO 8583 encoding/transport: `moov-io/iso8583` + `moov-io/iso8583-connection`
- Persistent signed-on 1LINK connection + SAF durability

### Changes in trojan-order

- **Intent enablement:** register `I_PAYPAK` behind `PAYPAK_ENABLED`
- **Downstream client:** wire the `safepay-paypak` client into `tracker.APIRouter` (new `PayPak` field)
- **Config:** `SAFEPAY_PAYPAK_URL` (+ TLS), and intent config (PK/PKR)
- **Void:** add `I_PAYPAK` branch in `pkg/order/service/void.go`
- **Reversal route:** the generic `/payments/v3/{tracker}/reversal` returns "unsupported for this intent", because PayPak reversal is automatic/internal to `safepay-paypak`
- **DB migrations:** add `tr_paypak_purchase`, `tr_paypak_refund`, `tr_paypak_void` migrations

### Changes in go-pay

- **Intent:** add `I_PAYPAK Intent = "PAYPAK"` + capability methods
- **Action kinds:** `A_CAPABILITIES_PAYPAK`, `A_PAYPAK_PURCHASE`, `A_PAYPAK_REFUND`, `A_PAYPAK_VOID`, `A_PAYPAK_REVERSAL`
- **Capabilities registry:** `I_PAYPAK → A_CAPABILITIES_PAYPAK`
- **Default action mapping:** `"PAYPAK:payment:raw" → A_PAYPAK_PURCHASE`
- **Action factory:** `ActionFromKind` + `RefundActionForIntent(I_PAYPAK)`
- **New `actions/paypak/` packages:** `capabilities/`, `purchase/`, `refund/`, `void/`
  - Map DE-39 to tracker state (`00` success; `58`/timeout → failed + reversal)
  - Run finalizers: `F_MANAGER`, `F_ACCOUNTANT`, `F_MESSENGER`, `F_ELASTICSEARCH`
- **APIRouter:** add `PayPak paypakclient.Client`

**PayPak client interface:**

```go
type Client interface {
    Capabilities(ctx context.Context, apiKey string, p *Payload) (*Response, error)
    Purchase(ctx context.Context, apiKey string, p *PurchaseRequest) (*Response, error) // single-message 0200 (auth+capture, DE-3=00)
    Refund(ctx context.Context, apiKey string, p *RefundRequest) (*Response, error)
    Void(ctx context.Context, apiKey string, p *VoidRequest) (*Response, error)
}
```

---

## 3. ISO 8583 Message Transformation & Mapping Design

### ISO 8583 message layer — `pkg/paypak-go`

This is the new protocol code. It converts the JSON requests into ISO 8583 wire messages and back, using **moov-io/iso8583** (codec) and **moov-io/iso8583-connection** (persistent connection + matching).

### Package shape

```
pkg/paypak-go/
  spec.go            1LINK MessageSpec: field defs DE-1…DE-128 (encoding/length rules)
  iso/
    base/            domain field types (PAN, Amount, STAN, RRN) + converters
    payments/        message factory + a builder per MTI (0200, 0220, 0420, …)
    packer.go        marshal a built message → wire bytes (via moov Pack)
    processor/       parse inbound (0210/0230/0430/0800) → domain
  connection.go      1LINK connection: sign-on, echo, STAN matching, MLI framing
  saf.go             SAF queue worker (durable reversal/advice retry)
```

### The 1LINK message spec (moov-io/iso8583)

The `MessageSpec` declares every data element's length, encoding, and length-prefix once — this is where the guide's S5/S6 encoding rules become code, and it is shared by all message types (the bitmap decides which fields are present per message). This is the full set of DEs across the messages Safepay handles (purchase, refund, void, reversal, network management); field types follow the 1LINK S10 definitions.

```go
var OneLinkSpec = &iso8583.MessageSpec{
  Fields: map[int]field.Field{
    0:   field.NewString(&field.Spec{Length: 4,   Description: "MTI",                  Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    1:   field.NewBitmap(&field.Spec{Length: 16,  Description: "Bitmap",               Enc: encoding.Binary, Pref: prefix.Binary.Fixed}),
    2:   field.NewString(&field.Spec{Length: 19,  Description: "PAN",                  Enc: encoding.ASCII,  Pref: prefix.ASCII.LL}),     // LLVAR
    3:   field.NewString(&field.Spec{Length: 6,   Description: "Processing Code",      Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    4:   field.NewString(&field.Spec{Length: 12,  Description: "Amount, Transaction",  Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed, Pad: padding.Left('0')}),
    5:   field.NewString(&field.Spec{Length: 12,  Description: "Amount, Settlement",   Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed, Pad: padding.Left('0')}),
    7:   field.NewString(&field.Spec{Length: 10,  Description: "Transmission Date/Time", Enc: encoding.ASCII, Pref: prefix.ASCII.Fixed}), // MMDDhhmmss
    9:   field.NewString(&field.Spec{Length: 8,   Description: "Conversion Rate, Settle", Enc: encoding.ASCII, Pref: prefix.ASCII.Fixed}),
    11:  field.NewString(&field.Spec{Length: 6,   Description: "STAN",                 Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    12:  field.NewString(&field.Spec{Length: 6,   Description: "Time, Local",          Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}), // hhmmss
    13:  field.NewString(&field.Spec{Length: 4,   Description: "Date, Local",          Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}), // MMDD
    14:  field.NewString(&field.Spec{Length: 4,   Description: "Date, Expiration",     Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}), // YYMM
    15:  field.NewString(&field.Spec{Length: 4,   Description: "Date, Settlement",     Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    16:  field.NewString(&field.Spec{Length: 4,   Description: "Date, Conversion",     Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    18:  field.NewString(&field.Spec{Length: 4,   Description: "Merchant Type (MCC)",  Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    22:  field.NewString(&field.Spec{Length: 3,   Description: "POS Entry Mode",       Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    23:  field.NewString(&field.Spec{Length: 3,   Description: "Card Sequence Number", Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    24:  field.NewString(&field.Spec{Length: 3,   Description: "Network Intl ID",      Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    25:  field.NewString(&field.Spec{Length: 2,   Description: "POS Condition Code",   Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    28:  field.NewString(&field.Spec{Length: 8,   Description: "Amount, Txn Fee",      Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    32:  field.NewString(&field.Spec{Length: 11,  Description: "Acquiring Inst ID",    Enc: encoding.ASCII,  Pref: prefix.ASCII.LL}),
    33:  field.NewString(&field.Spec{Length: 11,  Description: "Forwarding Inst ID",   Enc: encoding.ASCII,  Pref: prefix.ASCII.LL}),     // M+ added by 1LINK
    37:  field.NewString(&field.Spec{Length: 12,  Description: "RRN",                  Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    38:  field.NewString(&field.Spec{Length: 6,   Description: "Auth ID Response",     Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),  // response
    39:  field.NewString(&field.Spec{Length: 2,   Description: "Response Code",        Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),  // response
    41:  field.NewString(&field.Spec{Length: 8,   Description: "Terminal ID",          Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    42:  field.NewString(&field.Spec{Length: 15,  Description: "Card Acceptor ID",     Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    43:  field.NewString(&field.Spec{Length: 40,  Description: "Card Acceptor Name/Loc", Enc: encoding.ASCII, Pref: prefix.ASCII.Fixed}),
    44:  field.NewString(&field.Spec{Length: 27,  Description: "Additional Response Data", Enc: encoding.ASCII, Pref: prefix.ASCII.LL}),  // response
    47:  field.NewString(&field.Spec{Length: 999, Description: "Additional Data, National", Enc: encoding.ASCII, Pref: prefix.ASCII.LLL}),
    49:  field.NewString(&field.Spec{Length: 3,   Description: "Currency, Transaction", Enc: encoding.ASCII, Pref: prefix.ASCII.Fixed}),
    50:  field.NewString(&field.Spec{Length: 3,   Description: "Currency, Settlement", Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    52:  field.NewString(&field.Spec{Length: 8,   Description: "PIN Data",             Enc: encoding.Binary, Pref: prefix.Binary.Fixed}), // not used for eCommerce
    54:  field.NewString(&field.Spec{Length: 120, Description: "Additional Amounts",   Enc: encoding.ASCII,  Pref: prefix.ASCII.LLL}),
    55:  field.NewString(&field.Spec{Length: 255, Description: "ICC / EMV Data",       Enc: encoding.Binary, Pref: prefix.ASCII.LLL}),
    60:  field.NewString(&field.Spec{Length: 16,  Description: "Additional EMV Info",  Enc: encoding.ASCII,  Pref: prefix.ASCII.LLL}),
    61:  field.NewString(&field.Spec{Length: 999, Description: "Cardholder Auth Info", Enc: encoding.ASCII,  Pref: prefix.ASCII.LLL}),    // 3DS/OTP
    63:  field.NewString(&field.Spec{Length: 19,  Description: "Private Use Field",    Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),
    70:  field.NewString(&field.Spec{Length: 3,   Description: "Network Mgmt Info Code", Enc: encoding.ASCII, Pref: prefix.ASCII.Fixed}), // 0800/0810
    90:  field.NewString(&field.Spec{Length: 42,  Description: "Original Data Elements", Enc: encoding.ASCII, Pref: prefix.ASCII.Fixed}), // reversal/void
    95:  field.NewString(&field.Spec{Length: 42,  Description: "Replacement Amounts",  Enc: encoding.ASCII,  Pref: prefix.ASCII.Fixed}),  // partial reversal
    102: field.NewString(&field.Spec{Length: 28,  Description: "Account Identification 1", Enc: encoding.ASCII, Pref: prefix.ASCII.LL}),
    104: field.NewString(&field.Spec{Length: 999, Description: "Transaction Description", Enc: encoding.ASCII, Pref: prefix.ASCII.LLL}),  // DS txn id (MPGS eComm)
    120: field.NewString(&field.Spec{Length: 999, Description: "Record Data",          Enc: encoding.ASCII,  Pref: prefix.ASCII.LLL}),
    123: field.NewString(&field.Spec{Length: 256, Description: "Verification / Token Data", Enc: encoding.ASCII, Pref: prefix.ASCII.LLL}),
    124: field.NewString(&field.Spec{Length: 256, Description: "Supporting Information", Enc: encoding.ASCII, Pref: prefix.ASCII.LLL}),
    128: field.NewString(&field.Spec{Length: 8,   Description: "MAC",                  Enc: encoding.Binary, Pref: prefix.Binary.Fixed}), // only if 1LINK requires MAC
  },
}
```

### Message models — one struct per MTI

moov marshals/unmarshals via typed fields (`*field.String`) tagged with the DE number (`index`). There is one struct per message Safepay sends or receives. Only the DEs relevant to each message are listed — the bitmap reflects exactly these.

| MTI | Direction | Struct | DE-3 | Purpose |
| --- | --- | --- | --- | --- |
| `0200` | out | `Purchase0200` | `00` | eCommerce purchase (auth+capture) |
| `0210` | in | `Response0210` | — | Purchase / refund / void response |
| `0200` | out | `Refund0200` | `20` | eCommerce refund **request** (real-time), S13.11 |
| `0200` | out | `Void0200` | `02` | eCommerce void (references original via DE-90), S13.10 |
| `0420` | out | `Reversal0420` | — | Reversal advice (references original via DE-90), S13.5 |
| `0430` | in | `ReversalResponse0430` | — | Reversal-advice response |
| `0800` | out/in | `NetworkMgmt0800` | — | Sign-on / echo (DE-70) |
| `0810` | in/out | `NetworkMgmt0810` | — | Network-management response |

**Purchase — `0200` (DE-3=00), the full eCommerce field set:**

```go
type Purchase0200 struct {
    MTI                  *field.String `index:"0"`   // "0200"
    PAN                  *field.String `index:"2"`   // DE-2   (resolved from Vault token)
    ProcessingCode       *field.String `index:"3"`   // DE-3   "000000" (verify §10)
    Amount               *field.String `index:"4"`   // DE-4   minor units, 12, leading zeros
    TransmissionDateTime *field.String `index:"7"`   // DE-7   MMDDhhmmss
    STAN                 *field.String `index:"11"`  // DE-11
    TimeLocal            *field.String `index:"12"`  // DE-12  hhmmss
    DateLocal            *field.String `index:"13"`  // DE-13  MMDD
    Expiry               *field.String `index:"14"`  // DE-14  YYMM
    SettlementDate       *field.String `index:"15"`  // DE-15  MMDD            (M — ADDED)
    MerchantType         *field.String `index:"18"`  // DE-18  MCC
    POSEntryMode         *field.String `index:"22"`  // DE-22  e-Commerce (verify "81"/"810" §10.17)
    NetworkIntlID        *field.String `index:"24"`  // DE-24
    POSConditionCode     *field.String `index:"25"`  // DE-25                  (M — ADDED)
    AcquiringInstID      *field.String `index:"32"`  // DE-32  (merchant cfg)
    RRN                  *field.String `index:"37"`  // DE-37  (globally unique)
    TerminalID           *field.String `index:"41"`  // DE-41  (merchant cfg)
    CardAcceptorID       *field.String `index:"42"`  // DE-42  (merchant cfg)
    CardAcceptorNameLoc  *field.String `index:"43"`  // DE-43  (merchant cfg)
    AdditionalRespData   *field.String `index:"44"`  // DE-44  CVV2/CAVV result code (M — ADDED)
    AdditionalDataNat    *field.String `index:"47"`  // DE-47                  (M)
    CurrencyTxn          *field.String `index:"49"`  // DE-49  "586"
    CardholderAuth       *field.String `index:"61"`  // DE-61  CVV2 value / auth info (C)
    TxnDescription       *field.String `index:"104"` // DE-104 invoice/DS txn id (M)
    RecordData           *field.String `index:"120"` // DE-120 CAVV/UCAF cryptogram (M — ADDED)
}
```

**Response — `0210` (also the void response):** echoes the key fields and adds DE-38/DE-39.

```go
type Response0210 struct {
    MTI                  *field.String `index:"0"`   // "0210"
    PAN                  *field.String `index:"2"`
    ProcessingCode       *field.String `index:"3"`
    Amount               *field.String `index:"4"`
    TransmissionDateTime *field.String `index:"7"`
    STAN                 *field.String `index:"11"`  // matched to the request's STAN
    RRN                  *field.String `index:"37"`
    AuthIDResponse       *field.String `index:"38"`  // DE-38 approval code
    ResponseCode         *field.String `index:"39"`  // DE-39 → APPROVED(00)/DECLINED/58
    AdditionalResponse   *field.String `index:"44"`  // DE-44 (optional)
    ICCResponseData      *field.String `index:"55"`  // DE-55 (optional)
}
```

**Refund — `0200` (DE-3=20):**

```go
type Refund0200 struct {
    MTI                  *field.String `index:"0"`   // "0200"  (NOT 0220)
    PAN                  *field.String `index:"2"`
    ProcessingCode       *field.String `index:"3"`   // "200000" (DE-3 refund — verify §10)
    Amount               *field.String `index:"4"`   // refund amount (<= original)
    TransmissionDateTime *field.String `index:"7"`
    STAN                 *field.String `index:"11"`
    TimeLocal            *field.String `index:"12"`
    DateLocal            *field.String `index:"13"`
    SettlementDate       *field.String `index:"15"`  // DE-15                  (M — ADDED)
    MerchantType         *field.String `index:"18"`
    POSEntryMode         *field.String `index:"22"`  // DE-22                  (M — ADDED)
    NetworkIntlID        *field.String `index:"24"`
    AcquiringInstID      *field.String `index:"32"`
    RRN                  *field.String `index:"37"`  // this refund's own RRN
    TerminalID           *field.String `index:"41"`
    CardAcceptorID       *field.String `index:"42"`
    CardAcceptorNameLoc  *field.String `index:"43"`  // DE-43                  (M — ADDED)
    AdditionalDataNat    *field.String `index:"47"`  // DE-47                  (M — ADDED)
    CurrencyTxn          *field.String `index:"49"`
    OriginalData         *field.String `index:"90"`  // DE-90 → original purchase (C — links original)
}
```

**Void — `0200` (DE-3=02) — §13.10 (dedicated struct; field set differs from purchase):**

```go
type Void0200 struct {
    MTI                  *field.String `index:"0"`   // "0200"
    PAN                  *field.String `index:"2"`
    ProcessingCode       *field.String `index:"3"`   // "020000" (DE-3 void — verify §10)
    Amount               *field.String `index:"4"`
    TransmissionDateTime *field.String `index:"7"`
    STAN                 *field.String `index:"11"`
    TimeLocal            *field.String `index:"12"`
    DateLocal            *field.String `index:"13"`
    SettlementDate       *field.String `index:"15"`  // DE-15  (M)
    MerchantType         *field.String `index:"18"`
    POSEntryMode         *field.String `index:"22"`
    NetworkIntlID        *field.String `index:"24"`
    POSConditionCode     *field.String `index:"25"`  // DE-25  (M)
    AcquiringInstID      *field.String `index:"32"`
    RRN                  *field.String `index:"37"`
    TerminalID           *field.String `index:"41"`
    CardAcceptorID       *field.String `index:"42"`
    CardAcceptorNameLoc  *field.String `index:"43"`  // DE-43  (M)
    AdditionalDataNat    *field.String `index:"47"`  // DE-47  (M)
    CurrencyTxn          *field.String `index:"49"`
    OriginalData         *field.String `index:"90"`  // DE-90  (M) → original purchase
}
```

**Reversal — `0420`:** echoes the original's key fields and carries DE-90 (and DE-95 for a partial).

```go
type Reversal0420 struct {
    MTI                  *field.String `index:"0"`   // "0420"
    PAN                  *field.String `index:"2"`
    ProcessingCode       *field.String `index:"3"`
    Amount               *field.String `index:"4"`
    TransmissionDateTime *field.String `index:"7"`
    STAN                 *field.String `index:"11"`  // the reversal's OWN new STAN
    TimeLocal            *field.String `index:"12"`
    DateLocal            *field.String `index:"13"`
    SettlementDate       *field.String `index:"15"`  // DE-15  (M — ADDED)
    NetworkIntlID        *field.String `index:"24"`
    AcquiringInstID      *field.String `index:"32"`
    RRN                  *field.String `index:"37"`  // SAME RRN as the original
    TerminalID           *field.String `index:"41"`
    CurrencyTxn          *field.String `index:"49"`
    OriginalData         *field.String `index:"90"`  // DE-90 (M): orig MTI + orig STAN + orig datetime
    ReplacementAmt       *field.String `index:"95"`  // DE-95 (C): partial reversal only
}
```

**Network management — `0800` (sign-on / echo):**

```go
type NetworkMgmt0800 struct {
    MTI                  *field.String `index:"0"`   // "0800"
    TransmissionDateTime *field.String `index:"7"`
    STAN                 *field.String `index:"11"`
    NetworkIntlID        *field.String `index:"24"`  // DE-24 (M — ADDED)
    NetworkMgmtInfoCode  *field.String `index:"70"`  // DE-70: 001 sign-on, 002 sign-off, 301 echo
}
// 0810 response adds DE-39 (response code) to the same shape. Both primary AND secondary bitmaps are mandatory here.
```

### Factory — build a message per MTI

Each factory turns a domain request into a packed `*iso8583.Message`. The STAN comes from the per-connection counter; the **per-transaction STAN and RRN are persisted on `pk_payment`** so a later reversal/void can rebuild DE-90.

```go
const (
    procPurchase = "000000" // DE-3 sale  — verify §10
    procRefund   = "200000" // DE-3 refund — verify §10
    procVoid     = "020000" // DE-3 void   — verify §10
    posEntryEcom = "810"    // DE-22 e-Commerce — verify exact value (§10.17 says "81")
    posCondEcom  = "00"     // DE-25 POS condition code — verify §10.20
)

// Purchase — 0200 (DE-3=00), §13.9.
func (f *factory) Purchase(req PurchaseRequest, m Merchant, rrn, stan string) (*iso8583.Message, error) {
    now := f.clock.Now()
    msg := iso8583.NewMessage(OneLinkSpec)
    return msg, msg.Marshal(&Purchase0200{
        MTI:                  field.NewStringValue("0200"),
        PAN:                  field.NewStringValue(req.PAN),
        ProcessingCode:       field.NewStringValue(procPurchase),
        Amount:               field.NewStringValue(strconv.FormatInt(req.Amount, 10)), // spec pads to 12
        TransmissionDateTime: field.NewStringValue(now.Format("0102150405")),          // MMDDhhmmss
        STAN:                 field.NewStringValue(stan),
        TimeLocal:            field.NewStringValue(now.Format("150405")),
        DateLocal:            field.NewStringValue(now.Format("0102")),
        Expiry:               field.NewStringValue(req.Expiry),                        // YYMM
        SettlementDate:       field.NewStringValue(now.Format("0102")),                // DE-15 (settlement business date)
        MerchantType:         field.NewStringValue(m.MCC),                             // DE-18
        POSEntryMode:         field.NewStringValue(posEntryEcom),                      // DE-22
        NetworkIntlID:        field.NewStringValue(f.networkID),                       // DE-24
        POSConditionCode:     field.NewStringValue(posCondEcom),                       // DE-25
        AcquiringInstID:      field.NewStringValue(m.AcquiringInstitutionID),          // DE-32
        RRN:                  field.NewStringValue(rrn),                               // DE-37
        TerminalID:           field.NewStringValue(m.TerminalID),                      // DE-41
        CardAcceptorID:       field.NewStringValue(m.CardAcceptorID),                  // DE-42
        CardAcceptorNameLoc:  field.NewStringValue(m.NameLocation),                    // DE-43
        AdditionalRespData:   field.NewStringValue(req.Authentication.DE44()),         // DE-44 CVV2/CAVV result code
        AdditionalDataNat:    field.NewStringValue(m.AdditionalDataNational()),        // DE-47
        CurrencyTxn:          field.NewStringValue(currencyNumeric(req.Currency)),     // DE-49 PKR→586
        CardholderAuth:       field.NewStringValue(req.Authentication.DE61()),         // DE-61 CVV2 value
        TxnDescription:       field.NewStringValue(req.InvoiceNumber),                 // DE-104
        RecordData:           field.NewStringValue(req.Authentication.DE120()),        // DE-120 CAVV/UCAF
    })
}

// Refund — 0200 (DE-3=20), §13.11. Real-time request/response.
func (f *factory) Refund(p Payment, amount int64, rrn, stan string) (*iso8583.Message, error) {
    now := f.clock.Now()
    de90 := buildDE90("0200", p.STAN, p.TransmissionDateTime)
    msg := iso8583.NewMessage(OneLinkSpec)
    return msg, msg.Marshal(&Refund0200{
        MTI:                  field.NewStringValue("0200"),
        PAN:                  field.NewStringValue(p.PAN),
        ProcessingCode:       field.NewStringValue(procRefund),
        Amount:               field.NewStringValue(strconv.FormatInt(amount, 10)),     // <= original
        TransmissionDateTime: field.NewStringValue(now.Format("0102150405")),
        STAN:                 field.NewStringValue(stan),                              // refund's own STAN
        TimeLocal:            field.NewStringValue(now.Format("150405")),
        DateLocal:            field.NewStringValue(now.Format("0102")),
        SettlementDate:       field.NewStringValue(now.Format("0102")),                // DE-15
        MerchantType:         field.NewStringValue(p.MCC),
        POSEntryMode:         field.NewStringValue(posEntryEcom),                      // DE-22
        NetworkIntlID:        field.NewStringValue(f.networkID),
        AcquiringInstID:      field.NewStringValue(p.AcquiringInstitutionID),
        RRN:                  field.NewStringValue(rrn),                               // refund's own RRN
        TerminalID:           field.NewStringValue(p.TerminalID),
        CardAcceptorID:       field.NewStringValue(p.CardAcceptorID),
        CardAcceptorNameLoc:  field.NewStringValue(p.NameLocation),                    // DE-43
        AdditionalDataNat:    field.NewStringValue(p.AdditionalDataNational),          // DE-47
        CurrencyTxn:          field.NewStringValue(currencyNumeric(p.Currency)),
        OriginalData:         field.NewStringValue(de90),                              // DE-90 → original (C)
    })
}

// Void — 0200 (DE-3=02), §13.10. Pre-settlement cancel referencing original via DE-90.
func (f *factory) Void(p Payment, rrn, stan string) (*iso8583.Message, error) {
    now := f.clock.Now()
    de90 := buildDE90("0200", p.STAN, p.TransmissionDateTime)
    msg := iso8583.NewMessage(OneLinkSpec)
    return msg, msg.Marshal(&Void0200{
        MTI:                  field.NewStringValue("0200"),
        PAN:                  field.NewStringValue(p.PAN),
        ProcessingCode:       field.NewStringValue(procVoid),
        Amount:               field.NewStringValue(strconv.FormatInt(p.Amount, 10)),
        TransmissionDateTime: field.NewStringValue(now.Format("0102150405")),
        STAN:                 field.NewStringValue(stan),
        TimeLocal:            field.NewStringValue(now.Format("150405")),
        DateLocal:            field.NewStringValue(now.Format("0102")),
        SettlementDate:       field.NewStringValue(now.Format("0102")),                // DE-15
        MerchantType:         field.NewStringValue(p.MCC),
        POSEntryMode:         field.NewStringValue(posEntryEcom),
        NetworkIntlID:        field.NewStringValue(f.networkID),
        POSConditionCode:     field.NewStringValue(posCondEcom),                       // DE-25
        AcquiringInstID:      field.NewStringValue(p.AcquiringInstitutionID),
        RRN:                  field.NewStringValue(rrn),
        TerminalID:           field.NewStringValue(p.TerminalID),
        CardAcceptorID:       field.NewStringValue(p.CardAcceptorID),
        CardAcceptorNameLoc:  field.NewStringValue(p.NameLocation),                    // DE-43
        AdditionalDataNat:    field.NewStringValue(p.AdditionalDataNational),          // DE-47
        CurrencyTxn:          field.NewStringValue(currencyNumeric(p.Currency)),
        OriginalData:         field.NewStringValue(de90),                              // DE-90 → original
    })
}

// Reversal — 0420, §13.5. Reuses persisted original STAN/datetime for DE-90; same RRN as original.
func (f *factory) Reversal(p Payment, stan string) (*iso8583.Message, error) {
    now := f.clock.Now()
    de90 := buildDE90("0200", p.STAN, p.TransmissionDateTime)
    msg := iso8583.NewMessage(OneLinkSpec)
    return msg, msg.Marshal(&Reversal0420{
        MTI:                  field.NewStringValue("0420"),
        PAN:                  field.NewStringValue(p.PAN),
        ProcessingCode:       field.NewStringValue(procPurchase),
        Amount:               field.NewStringValue(strconv.FormatInt(p.Amount, 10)),
        TransmissionDateTime: field.NewStringValue(now.Format("0102150405")),
        STAN:                 field.NewStringValue(stan),                              // reversal's OWN new STAN
        TimeLocal:            field.NewStringValue(now.Format("150405")),
        DateLocal:            field.NewStringValue(now.Format("0102")),
        SettlementDate:       field.NewStringValue(now.Format("0102")),                // DE-15
        NetworkIntlID:        field.NewStringValue(f.networkID),
        AcquiringInstID:      field.NewStringValue(p.AcquiringInstitutionID),
        RRN:                  field.NewStringValue(p.RRN),                             // SAME RRN as original
        TerminalID:           field.NewStringValue(p.TerminalID),
        CurrencyTxn:          field.NewStringValue(currencyNumeric(p.Currency)),
        OriginalData:         field.NewStringValue(de90),                              // DE-90 → original
        // ReplacementAmt (DE-95) set only for partial reversal
    })
}

// network0800 builds a sign-on/echo; SignOn and Echo differ only by DE-70.
func (f *factory) network0800(infoCode, stan string) (*iso8583.Message, error) {
    now := f.clock.Now()
    msg := iso8583.NewMessage(OneLinkSpec)
    return msg, msg.Marshal(&NetworkMgmt0800{
        MTI:                  field.NewStringValue("0800"),
        TransmissionDateTime: field.NewStringValue(now.Format("0102150405")),
        STAN:                 field.NewStringValue(stan),
        NetworkIntlID:        field.NewStringValue(f.networkID),                       // DE-24 (M)
        NetworkMgmtInfoCode:  field.NewStringValue(infoCode),                          // DE-70
    })
}

func (f *factory) SignOn(stan string) (*iso8583.Message, error) { return f.network0800("001", stan) }
func (f *factory) Echo(stan string)   (*iso8583.Message, error) { return f.network0800("301", stan) }
```

---

## 4. Connection Lifecycle — moov-io/iso8583-connection

`moov-io/iso8583-connection` manages the persistent TCP connection between Safepay and the 1LINK switch.

The library provides several capabilities that would otherwise need to be implemented manually:

- MLI framing
- Request/response matching using STAN
- Idle connection keep-alive (Ping)
- Inbound and unsolicited message handling

### Connection setup

When building the connection, Safepay configures:

- 1LINK TCP address
- `OneLinkSpec`
- MLI reader/writer
- Connection handlers

### MLI reader / writer

The connection uses the 1LINK Message Length Indicator (MLI) format, implemented via `network.NewBinary2BytesHeader`.

```
Read:
  2 bytes header → extract message length → read ISO8583 payload

Write:
  ISO8583 message → prepend 2-byte length header → send over TCP
```

### Send timeout

```
SendTimeout = 58 seconds
```

Defines how long a `Send()` call waits for the matching ISO8583 response:

```
0200 Request → wait up to 58 seconds → 0210 Response
```

### Idle keep-alive

```
IdleTime = 30 seconds
```

Keeps the TCP connection active when there is no financial traffic.

### Registered handlers

- **InboundMessageHandler** — handles unsolicited messages, late responses, and asynchronous network messages
- **ConnectionEstablished handler** — sign-on after connection; validates 1LINK availability
- **ConnectionClosed handler** — reconnect handling; restores connection state

### Connection establishment & sign-on

Runs on every connection/reconnection:

```
Connect()
  → TCP connection established
  → ConnectionEstablished handler triggered
  → Create 0800 Sign-On message (DE-70 = 001)
  → conn.Send()
  → Receive 0810 response
  → Check DE-39
```

Decision:

```
DE-39 = 00   → Mark connection READY → allow financial transactions
DE-39 != 00  → Connection not ready → close connection → reconnect with backoff
```

**Rule:** purchase, refund, and void requests are not allowed until sign-on succeeds.

### Idle keep-alive (Echo)

Maintains healthy TCP connectivity:

```
Socket idle for 30 seconds
  → PingHandler triggered
  → Create 0800 Echo (DE-70 = 301)
  → conn.Send()
  → Receive 0810
```

- **Success:** connection remains active
- **Failure (timeout/error):** close connection → reconnect → perform sign-on again

### Financial message flow (Purchase)

The normal payment flow:

```
Purchase Service
  → Create ISO8583 0200 message
  → Generate unique STAN
  → conn.Send(0200)
  → Library: packs ISO8583 message, adds MLI header,
             writes TCP payload, waits for response
```

1LINK response:

```
0210 Response
  → Library matches response using STAN (DE-11)
  → Send() returns response
```

Response handling:

| Outcome | Condition | Action |
| --- | --- | --- |
| Approved | DE-39 = `00` | Store approval code (DE-38) |
| Declined | DE-39 != `00` | Map response code; mark transaction declined |
| Timeout | No response within 58s | Mark transaction failed; create SAF reversal |

### STAN matching

The library correlates requests and responses using STAN:

```
0200  STAN = 123456
0210  STAN = 123456   → matched response
```

**Requirement:** every in-flight transaction must have a unique STAN on a connection. SAF retries reuse the **same STAN** to support 1LINK deduplication.

### Inbound / unsolicited messages

Some messages arrive outside the normal request-response flow (1LINK network messages, delayed financial responses):

```
Inbound Message → check MTI

Network message:
  0800 → reply with 0810

Late financial response:
  0210 / 0230 / 0430
    → lookup using STAN/RRN
    → reconcile transaction state
    → avoid duplicate processing
```

### Disconnect & recovery

```
Socket disconnected
  → ConnectionClosed handler
  → schedule reconnect
  → reconnect
  → run sign-on again

Meanwhile:
Active transaction timeout
  → create SAF reversal
  → persist state in database
```

No transaction state is lost because recovery depends on durable storage.

---

## 5. Schema Design & Data Modelling

### What lives where

- **safepay-paypak DB (new, authoritative)** — stores the full PayPak lifecycle and audit data:
  - Purchases (payments), refunds, voids
  - Raw outbound 1LINK ISO 8583 requests and inbound responses
  - SAF store (durable retries for reversals / advices)
  - Merchant credentials (PayPak-specific DE fields)
- **trojan-order DB (existing, thin mirror)** — stores per-intent "pointers" tied to the tracker, similar to `tr_cybersource_*` / `tr_mpgs_*`:
  - One row per intent, linked to `tr_tracker_v2`
  - A `reference` token that points back to the authoritative `pk_*` record in paypak-adapter

### safepay-paypak schema (prefix `pk_`)

#### 1) Merchant credentials & enablement (`pk_merchant`)

PayPak/1LINK requires merchant identifiers (DE-32/41/42/18) that don't exist in the platform's generic merchant record, so they must be stored somewhere.

**Ownership decision:** keep these credentials local to safepay-paypak (no hot-path roundtrip; mirrors hypersource's `tr_merchant`) or source them from a central merchant-onboarding system. This design assumes **local ownership**.

At request time, we look up the merchant by API key and use these values to build every ISO message.

```sql
CREATE TABLE pk_merchant (
  id                          BIGINT PRIMARY KEY AUTO_INCREMENT,
  token                       VARCHAR(42)  NOT NULL,
  client_id                   VARCHAR(64)  NOT NULL,            -- Safepay merchant api key
  enabled                     TINYINT(1)   NOT NULL DEFAULT 0,
  acquiring_institution_id    VARCHAR(11)  NOT NULL,            -- DE-32
  forwarding_institution_id   VARCHAR(11)  NULL,                -- DE-33 (if applicable)
  terminal_id                 VARCHAR(8)   NOT NULL,            -- DE-41
  card_acceptor_id            VARCHAR(15)  NOT NULL,            -- DE-42 (merchant id)
  merchant_category_code      VARCHAR(4)   NOT NULL,            -- DE-18 (MCC)
  card_acceptor_name_location VARCHAR(40)  NULL,                -- DE-43
  country_code                CHAR(2)      NOT NULL DEFAULT 'PK',
  currency                    CHAR(3)      NOT NULL DEFAULT 'PKR',
  created_at                  DATETIME     NOT NULL,
  updated_at                  DATETIME     NOT NULL,
  UNIQUE KEY uniq_pk_merchant_token (token),
  UNIQUE KEY uniq_pk_merchant_client (client_id)
);
```

#### 2) Purchase lifecycle root (`pk_payment`)

One row per purchase (`0200` / DE-3 = `00`), i.e. auth+capture. Everything else (refund/void/reversal) hangs off this record.

Key design points:

- `rrn` (DE-37) is globally unique and used for correlation
- `stan` (DE-11) is persisted per transaction (and reused for reversal DE-90)
- `status` captures the durable business outcome (including reversal)

```sql
CREATE TABLE pk_payment (
  id                    BIGINT PRIMARY KEY AUTO_INCREMENT,
  token                 VARCHAR(42)  NOT NULL,                  -- public reference returned to go-pay
  tracker               VARCHAR(42)  NOT NULL,                  -- trojan-order tracker token
  merchant_id           BIGINT       NOT NULL,                  -- FK pk_merchant.id
  status                ENUM('initiated','approved','declined','failed','reversed')
                                     NOT NULL DEFAULT 'initiated',
  idempotency_key       VARCHAR(255) NULL,                      -- merchant retry protection
  amount                BIGINT       NOT NULL,                  -- minor units
  currency              CHAR(3)      NOT NULL,                  -- ISO alpha; DE-49 mapped to numeric
  processing_code       VARCHAR(6)   NOT NULL DEFAULT '000000', -- DE-3
  rrn                   VARCHAR(12)  NOT NULL,                  -- DE-37 (globally unique)
  stan                  VARCHAR(6)   NOT NULL,                  -- DE-11 (per-txn value, persisted)
  transmission_datetime VARCHAR(10)  NOT NULL,                  -- DE-7 (MMDDhhmmss)
  response_code         VARCHAR(2)   NULL,                      -- DE-39
  approval_code         VARCHAR(6)   NULL,                      -- DE-38
  pan_token             VARCHAR(64)  NULL,                      -- Vault token (never raw PAN)
  card_bin              VARCHAR(8)   NULL,                      -- display only
  card_last4            VARCHAR(4)   NULL,                      -- display only
  created_at            DATETIME     NOT NULL,
  updated_at            DATETIME     NOT NULL,

  UNIQUE KEY uniq_pk_payment_token (token),
  UNIQUE KEY uniq_pk_payment_rrn (rrn),
  UNIQUE KEY uniq_pk_payment_idem (merchant_id, idempotency_key),

  KEY idx_pk_payment_tracker (tracker),
  KEY idx_pk_payment_status (status),

  CONSTRAINT fk_pk_payment_merchant FOREIGN KEY (merchant_id) REFERENCES pk_merchant(token)
);
```

#### 3) Refund (`pk_refund`)

```sql
CREATE TABLE pk_refund (
  id             BIGINT PRIMARY KEY AUTO_INCREMENT,
  token          VARCHAR(42) NOT NULL,                          -- public reference
  payment_id     BIGINT      NOT NULL,                          -- FK pk_payment.token
  status         ENUM('refunded','declined','failed') NOT NULL,
  amount         BIGINT      NOT NULL,                          -- minor units (<= remaining refundable)
  currency       CHAR(3)     NOT NULL,
  rrn            VARCHAR(12) NOT NULL,                          -- this refund's own DE-37
  stan           VARCHAR(6)  NOT NULL,
  response_code  VARCHAR(2)  NULL,                              -- DE-39 on 0230
  reason         VARCHAR(255) NULL,
  created_at     DATETIME    NOT NULL,
  updated_at     DATETIME    NOT NULL,
  UNIQUE KEY uniq_pk_refund_token (token),
  UNIQUE KEY uniq_pk_refund_rrn (rrn),
  KEY idx_pk_refund_payment (payment_id),
  CONSTRAINT fk_pk_refund_payment FOREIGN KEY (payment_id) REFERENCES pk_payment(token)
);
```

#### 4) Void (`pk_void`)

Represents a pre-settlement cancel (`0200` / `0210`, DE-3 = `02`), referencing the original transaction via DE-90.

```sql
CREATE TABLE pk_void (
  id             BIGINT PRIMARY KEY AUTO_INCREMENT,
  token          VARCHAR(42) NOT NULL,
  payment_id     BIGINT      NOT NULL,                          -- FK pk_payment.token
  status         ENUM('initiated','voided','declined','failed') NOT NULL DEFAULT 'initiated',
  rrn            VARCHAR(12) NOT NULL,                          -- this void's own DE-37
  stan           VARCHAR(6)  NOT NULL,
  response_code  VARCHAR(2)  NULL,
  created_at     DATETIME    NOT NULL,
  updated_at     DATETIME    NOT NULL,
  UNIQUE KEY uniq_pk_void_token (token),
  UNIQUE KEY uniq_pk_void_rrn (rrn),
  KEY idx_pk_void_payment (payment_id),
  CONSTRAINT fk_pk_void_payment FOREIGN KEY (payment_id) REFERENCES pk_payment(token)
);
```

#### 5) Reversal (system-driven) — represented without a dedicated table

Reversal is `0420` / `0430`. It is **not** modelled as a separate entity:

- Queue + retry state: `pk_saf_store`
- Wire detail: `pk_request` / `pk_response`
- Business state: `pk_payment.status = 'reversed'`
- DE-90 inputs: original `pk_payment.stan` and `pk_payment.transmission_datetime`

#### 6) ISO message audit (`pk_request`, `pk_response`)

Requirement: persist both the outbound request and inbound response.

Notes:

- Requests/responses are separate tables because they carry different meaningful columns
- `raw_message` must be stored with DE-2 masked and DE-52/55 stripped (PCI)
- `parsed_message` is optional JSON for audit/reconciliation/disputes

```sql
CREATE TABLE pk_request (
  id              BIGINT PRIMARY KEY AUTO_INCREMENT,
  mti             VARCHAR(4)  NOT NULL,                         -- 0200/0220/0420/0800
  processing_code VARCHAR(6)  NULL,                             -- DE-3
  rrn             VARCHAR(12) NULL,                             -- DE-37 (correlation key)
  stan            VARCHAR(6)  NULL,                             -- DE-11
  raw_message     BLOB        NOT NULL,                         -- packed bytes, PAN/PIN masked
  parsed_message  JSON        NULL,                             -- decoded fields for audit
  created_at      DATETIME    NOT NULL,
  KEY idx_pk_request_corr (rrn, stan)
);

CREATE TABLE pk_response (
  id              BIGINT PRIMARY KEY AUTO_INCREMENT,
  mti             VARCHAR(4)  NOT NULL,                         -- 0210/0230/0430/0810
  rrn             VARCHAR(12) NULL,                             -- DE-37 (matches the request's RRN)
  stan            VARCHAR(6)  NULL,                             -- DE-11
  response_code   VARCHAR(2)  NULL,                             -- DE-39
  approval_code   VARCHAR(6)  NULL,                             -- DE-38
  raw_message     BLOB        NOT NULL,
  parsed_message  JSON        NULL,
  created_at      DATETIME    NOT NULL,
  KEY idx_pk_response_corr (rrn, stan)
);
```

#### 7) SAF store (durable retry queue) (`pk_saf_store`)

SAF is the durable queue for reversals.

Correlation:

- This table is keyed around `rrn` / `original_rrn` (not `payment_id`)
- The stored `iso_message` is fully built so the worker can resend as-is
- On acknowledgement, the worker finds the payment by `original_rrn` to update state

```sql
CREATE TABLE pk_saf_store (
  id              BIGINT PRIMARY KEY AUTO_INCREMENT,
  kind            ENUM('reversal') NOT NULL,
  txn_key         VARCHAR(64) NOT NULL,                         -- DE-2 + DE-7 + DE-11 + DE-37
  rrn             VARCHAR(12) NOT NULL,                         -- this message's own DE-37
  original_rrn    VARCHAR(12) NULL,                             -- the purchase being reversed/refunded
  iso_message     BLOB        NOT NULL,                         -- the fully-built message to (re)send
  state           ENUM('pending','in_flight','acknowledged','exhausted') NOT NULL DEFAULT 'pending',
  trigger_reason  ENUM('timeout','link_down','ack_lost','host_unavailable','advice') NOT NULL,
  attempts        INT         NOT NULL DEFAULT 0,
  max_attempts    INT         NOT NULL,                         -- the SAF counter
  next_attempt_at DATETIME    NOT NULL,
  last_error      VARCHAR(255) NULL,
  created_at      DATETIME    NOT NULL,
  updated_at      DATETIME    NOT NULL,
  KEY idx_pk_saf_due (state, next_attempt_at),                 -- claim query
  KEY idx_pk_saf_original (original_rrn)
);
```

**STAN counter:** not a table — it is an in-memory per-connection counter (resets on restart; harmless because RRN ensures global uniqueness). The per-transaction STAN needed for DE-90 is taken from `pk_payment.stan`.

### trojan-order schema (thin tracker-side mirror)

trojan-order keeps a thin per-intent record linked to the tracker — a pointer (`reference`) to the authoritative `pk_*` record in safepay-paypak.

```sql
CREATE TABLE tr_paypak_purchase (
  id            BIGINT PRIMARY KEY AUTO_INCREMENT,
  token         VARCHAR(42) NOT NULL,
  tracker       VARCHAR(42) NOT NULL,                           -- FK tr_tracker_v2.token
  attempt       VARCHAR(43) NOT NULL,
  reference     VARCHAR(42) NOT NULL,                           -- → pk_payment.token
  rrn           VARCHAR(12) NOT NULL,
  response_code VARCHAR(2)  NULL,
  amount        BIGINT      NOT NULL,
  currency      CHAR(3)     NOT NULL,
  created_at    DATETIME    NOT NULL,
  updated_at    DATETIME    NOT NULL,

  UNIQUE KEY uniq_tr_paypak_purchase_token(token),

  KEY idx_tr_paypak_purchase_tracker(tracker),
  KEY idx_tr_paypak_purchase_attempt(attempt),

  CONSTRAINT fk_paypak_purchase_tracker FOREIGN KEY(tracker)
    REFERENCES tr_tracker_v2(token)
    ON DELETE CASCADE,

  CONSTRAINT fk_paypak_purchase_attempt FOREIGN KEY(attempt)
    REFERENCES tr_attempt(token)
    ON DELETE CASCADE
);
-- tr_paypak_refund and tr_paypak_void follow the same shape
-- (tracker, reference → pk_refund/pk_void.token, rrn, response_code, amount/currency).
```

The existing `tr_tracker_v2` simply carries `intent = 'PAYPAK'`; no new tracker table is needed.

### PAN / PCI rules (storage)

- Prefer receiving a **Vault token** instead of raw PAN in the purchase request
- **Never** persist full PAN in cleartext
  - `pk_payment` stores: `pan_token`, plus display-only `card_bin` and `card_last4`
- For ISO message persistence:
  - `pk_request` and `pk_response` must have **DE-2 masked**
  - **Strip DE-52 (PIN) and DE-55 (ICC)** before writing to storage

### Persistence model

`safepay-paypak` maintains the **authoritative** transaction lifecycle. `trojan-order` only stores tracker-side references required for intent execution.

Soft correlations (by RRN/STAN, not hard FKs) exist between the SAF store and payment records — late/unsolicited ISO responses arrive with only those keys, so the SAF table can't depend on a foreign key existing yet.

---

## 6. API Contracts — safepay-paypak Internal API

### Goal

HTTP contracts that `safepay-paypak` exposes to `go-pay` for:

- Capability discovery
- Purchase
- Refund
- Void

### API principles

- **Amounts originate server-side.** `amount`/`currency` are derived from the trojan-order tracker and passed down by go-pay. The adapter trusts go-pay (its service caller), **not** the browser/checkout; raw client values are never accepted directly.
- **Card data by reference.** PAN is supplied as a **Vault token** wherever possible (→ DE-2 after resolution). A raw PAN is accepted only for entry modes that require it and is never persisted in clear — store BIN + last4 only.
- **Idempotency (HTTP header):** `purchase`, `refund`, and `void` are idempotent via the `Idempotency-Key` header.
  - The adapter persists the key (`pk_payment.idempotency_key`, unique per merchant) and, on a repeated key, **returns the original outcome** instead of sending a second message.
  - This is the **go-pay ↔ adapter** de-dup boundary. The **adapter ↔ 1LINK** boundary is separate: retries to the switch reuse the **same RRN and STAN** so 1LINK de-duplicates (DE-39 = `10`).
- **Authentication:** service-to-service auth between `go-pay` and `safepay-paypak`.
  - The acquiring merchant is identified by the **`X-SFPY-MERCHANT-KEY`** header.
  - Merchant 1LINK credentials (DE-18/32/41/42/43) are resolved server-side from `pk_merchant` — **never** accepted in the request.
- **Standard error envelope** on every non-2xx response.

### Standard error envelope

```json
{
  "error": {
    "code": "paypak_merchant_not_enabled",
    "message": "Merchant is not enabled for PayPak acquiring.",
    "request_id": "req_8f2a1c",
    "details": {}
  }
}
```

### 1) Get PayPak capability for a merchant

Used by the `A_CAPABILITIES_PAYPAK` action during `service.Setup`. This is a **provisioning gate**, not a payment operation: it answers "is this merchant enabled for PayPak, and what can it do?" — keyed only on the merchant, with no card data or amount. Mirrors Cybersource's `GET /hypersource/v1/payments/schemes`.

```
GET /paypak/v1/payments/schemes
```

**Request** — headers only:

```
X-SFPY-MERCHANT-KEY: <merchant api key>
```

**Response 200:**

```json
{
  "capabilities": {
    "enabled": true,
    "scheme": "paypak",
    "country_code": "PK",
    "supported_currencies": ["PKR"]
  }
}
```

Server behavior: `FindMerchant(X-SFPY-MERCHANT-KEY)` → return `enabled = pk_merchant.enabled`. go-pay consumes `enabled` to decide whether PayPak is offered and to stamp the next action.

**Errors:**

| HTTP | Code | Meaning |
| --- | --- | --- |
| 401 | `paypak_unauthorized` | Missing or invalid service / merchant credentials. |
| 404 | `paypak_merchant_not_found` | No merchant matches `X-Merchant-Key`. |

### 2) Purchase (single-message auth + capture)

A PayPak eCommerce payment is a **single-message purchase** (`0200`/`0210`, DE-3 = `00`) that authorizes **and** captures in one step — there is no separate capture call.

```
POST /paypak/v1/payments/purchase
```

**Headers:**

```
X-SFPY-MERCHANT-KEY: <merchant api key>
Idempotency-Key: <caller-generated unique key>
```

**Request:**

```json
{
  "tracker": "trk_abc123",
  "purchase_totals": {
    "amount": 150000,
    "currency": "PKR"
  },
  "payment_method": {
    "pan_token": "vault_tok_9f1c",
    "expiry": "2708",
    "sequence_number": "001"
  },
  "invoice_number": "ORD-2026-00042"
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `tracker` | yes | Order tracker token; the purchase is recorded against it. |
| `purchase_totals.amount` | yes | Minor units (paisa). Server-authoritative. |
| `purchase_totals.currency` | yes | ISO-4217 alpha; mapped to DE-49 numeric (`PKR → 586`). |
| `payment_method.pan_token` | yes | Vault token (preferred). `pan` (raw) only if the entry mode requires it. → DE-2. |
| `payment_method.expiry` | yes | `YYMM`. → DE-14. |
| `payment_method.sequence_number` | no | Card sequence. → DE-23. Example: a household account `2205...9012` has a primary card (`sequence 001`) and a supplementary card for a family member (`sequence 002`). Same PAN on the wire (DE-2), different DE-23. |
| `invoice_number` | yes | **Transaction Description / invoice number** → DE-104. |

**Server behavior:**

1. Authenticate the service call; resolve merchant from `X-SFPY-MERCHANT-KEY`; load its 1LINK credentials (DE-32/41/42) and MCC (DE-18); reject if not `enabled`.
2. Idempotency: if `(merchant_id, Idempotency-Key)` already exists, return that `pk_payment`'s outcome without sending a new message.
3. Allocate STAN; persist `pk_payment` (status `initiated`, with `rrn`/`stan`/`transmission_datetime`).
4. Build the `0200` (DE-3 = `00`) via `pkg/paypak-go`; persist outbound message to `pk_request`.
5. `conn.Send(0200)` to 1LINK; on `0210`, persist inbound message to `pk_response` and result to `pk_payment`; map **DE-39** to `status`.
6. On no `0210` within 58s (or DE-39 = `58`):
   - mark `FAILED`
   - enqueue a `0420` reversal into the SAF store
   - return `status: "FAILED"` with `reversal_initiated: true`

**Response 200:**

```json
{
  "status": "APPROVED",
  "purchase": {
    "reference": "pk_req_7c4d2e",
    "tracker": "trk_abc123",
    "rrn": "416914123456",
    "stan": "001234",
    "amount": 150000,
    "currency": "PKR",
    "response_code": "00",
    "approval_code": "A1B2C3",
    "card": { "scheme": "paypak", "bin": "220512", "last4": "9012" },
    "created_at": "2026-06-18T14:30:05+05:00"
  }
}
```

`status` is one of:

- `APPROVED` (DE-39 = `00`)
- `DECLINED` (issuer declined; `response_code` carries the DE-39 reason)
- `FAILED` (timeout/uncertain; `reversal_initiated: true`)

A `DECLINED` response is still an HTTP `200`. `reference` is **`pk_payment.token`** (trojan-order stores it as `tr_paypak_purchase.reference`).

**Errors:**

| HTTP | Code | Meaning |
| --- | --- | --- |
| 400 | `paypak_invalid_request` | Body malformed or required field missing. |
| 401 | `paypak_unauthorized` | Missing/invalid credentials. |
| 403 | `paypak_merchant_not_enabled` | Merchant not enabled for PayPak. |
| 409 | `paypak_duplicate_transaction` | 1LINK reported a duplicate (DE-39 = `10`); original outcome returned in `details`. |
| 422 | `paypak_unsupported_currency` | Currency not supported (PayPak is PKR-only). |
| 502 | `paypak_switch_unavailable` | Link down / not signed on to 1LINK. |
| 504 | `paypak_switch_timeout` | No `0210` within the timeout; a reversal has been queued. |

### 3) Refund (online return)

```
POST /paypak/v1/payments/refund
```

**Headers:**

```
X-SFPY-MERCHANT-KEY: <merchant api key>
Idempotency-Key: <caller-generated unique key>
```

**Request:**

```json
{
  "tracker": "trk_abc123",
  "original_payment_reference": "pk_req_7c4d2e",
  "original_rrn": "416914123456",
  "amount": 150000,
  "currency": "PKR",
  "reason": "customer_return"
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `original_payment_reference` | yes | The `pk_payment.token` of the settled purchase being refunded. |
| `original_rrn` | yes | RRN of the original purchase (carried for matching). |
| `amount` | yes | Minor units; ≤ original amount. Partial refunds supported. |
| `reason` | no | Free-text/coded reason for audit. |

**Response 200:**

```json
{
  "status": "PENDING",
  "refund": {
    "reference": "pk_rfnd_3a91",
    "tracker": "trk_abc123",
    "original_reference": "pk_req_7c4d2e",
    "rrn": "416914512345",
    "amount": 150000,
    "currency": "PKR",
    "response_code": "00",
    "approval_code": "R9X2K1"
  }
}
```

`status` is one of:

- `REFUNDED` (DE-39 = `00`)
- `DECLINED`
- `FAILED` (SAF exhausted / rejected)

When acknowledged, `response_code` carries DE-39.

**Errors:**

| HTTP | Code | Meaning |
| --- | --- | --- |
| 400 | `paypak_invalid_request` | Body malformed or required field missing. |
| 404 | `paypak_original_not_found` | No purchase matches `original_reference`. |
| 409 | `paypak_refund_exceeds_balance` | Requested amount exceeds refundable balance. |
| 422 | `paypak_not_refundable` | Original is not in a refundable state. |

### 4) Void (pre-settlement cancel)

Void is a **real-time** `0200`/`0210` with DE-3 = `02` that references the original purchase via **DE-90**.

`go-pay` decides void vs refund by settlement state and calls the right endpoint; the adapter just executes the void.

```
POST /paypak/v1/payments/void
```

**Headers:**

```
X-SFPY-MERCHANT-KEY: <merchant api key>
Idempotency-Key: <caller-generated unique key>
```

**Request:**

```json
{
  "tracker": "trk_abc123",
  "original_payment_reference": "pk_req_7c4d2e"
}
```

**Server behavior:**

1. Resolve the original purchase; load persisted `original_stan` and `transmission_dt` for **DE-90**.
2. Persist **`pk_void`** (`status = 'initiated'`) with a **fresh** STAN/RRN and `amount`/`currency` copied from the original (the void `0200` carries DE-4).
3. Build the `0200` (DE-3 = `02`) with DE-90 → original; persist outbound to **`pk_request`**; `conn.Send`; await `0210`.
4. Map DE-39 → `pk_void.status`; the authorization hold is released on approval.

**Response 200:**

```json
{
  "status": "VOIDED",
  "void": {
    "reference": "pk_void_55b2",
    "tracker": "trk_abc123",
    "original_reference": "pk_req_7c4d2e",
    "rrn": "416914990001",
    "response_code": "00"
  }
}
```

`status` is `VOIDED` (DE-39 = `00`), `DECLINED`, or `FAILED`.

**Errors:**

| HTTP | Code | Meaning |
| --- | --- | --- |
| 400 | `paypak_invalid_request` | Body malformed or required field missing. |
| 404 | `paypak_original_not_found` | No purchase matches `original_reference`. |
| 409 | `paypak_already_settled` | Original already settled — caller should refund instead of void. |
| 502 | `paypak_switch_unavailable` | Link down / not signed on. |
| 504 | `paypak_switch_timeout` | No `0210` within the timeout; a reversal has been queued. |

### Reversal (system-internal; not an endpoint)

Reversal has **no HTTP contract**. It is triggered automatically inside `safepay-paypak` when a purchase times out (no `0210` in 58s, or DE-39 = `58`):

- Enqueue a `0420` into **`pk_saf_store`** (`kind = 'reversal'`)
- The SAF worker drives it to acknowledgement (`0430`), retrying with the **same STAN/RRN** until acknowledged or the SAF counter is exhausted
- `go-pay` / `trojan-order` never call it

(An optional ops-only `POST /paypak/v1/internal/reversals/replay` may be exposed for manual recovery, behind admin auth.)