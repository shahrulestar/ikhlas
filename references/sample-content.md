# Sample content

Realistic English and Malay copy for Figma mockups and HTML prototypes, so screens never show lorem ipsum. Values are examples taken from existing IKHLAS screens. They are not live prices: label them as sample data in any handoff.

## Rules

- Currency is always `MYR` with a space, thousands comma and no decimals for prices ("MYR 4,990"). Payment amounts in receipts use two decimals ("MYR 101.00").
- Dates: `7 January 2025` (day month year, no comma). Add the Hijri date after a bullet: `7 January 2025 • 7 Rajab 1446 H`.
- Times: `08:41 AM`, 12-hour with AM/PM.
- Greeting: guest "Assalamualaikum", registered "Assalamualaikum Ahmad".
- Use a Malay string in at least one card per screen to test wrapping and the 2-line clamp ([patterns/states.md](patterns/states.md#long-text)).

## Home

| Element | English | Malay |
|---------|---------|-------|
| Greeting (registered) | Assalamualaikum Ahmad | Assalamualaikum Ahmad |
| Date line | 7 January 2025 • 7 Rajab 1446 H | 7 Januari 2025 • 7 Rejab 1446 H |
| Prayer header | Asr 4:32 PM · Kuala Lumpur | Asar 4:32 PTG · Kuala Lumpur |
| Section title | Explore our services | Terokai perkhidmatan kami |

## Products

| Product | Title | Price line |
|---------|-------|-----------|
| Umrah | Umrah Super Economy | From MYR 4,990 |
| Umrah | Umrah Premium | From MYR 8,090 |
| Qurban | Cow Portion | MYR 350 per portion |
| Aqiqah | Aqiqah Package | MYR 898 |
| Sadaqah | Sadaqah campaign | MYR 231,990 collected |
| Zakat | Zakat Pendapatan | — |

## Zakat

- Payee: Lembaga Zakat Selangor
- Zakat types: Zakat Pendapatan (income), Zakat Simpanan (savings), Zakat Fitrah
- Receipt: Zakat Amount `MYR 100.00` · Transaction Fees `MYR 1.00` · Total Amount `MYR 101.00`
- Payment method: Online Banking, CIMB Clicks · Date Paid `03 July 2025, 12:31 PM`

More receipt rows per product: [components/activity-detail.md](components/activity-detail.md).

## Feedback copy

| Use | Copy |
|-----|------|
| Info notice | Please enter participant's name exactly as it appears on the IC. |
| Error notice | Notification permissions are denied. Tap here to allow them. |
| Toast | Profile updated |
| Session toast | Sorry. Your session has expired. Please log in again. |
| Snackbar | Reminder set for Birthday of Prophet Muhammad on 25 August 2026 |
| Error dialog | Oops! Something went wrong / Please try again. / Cancel · Try Again |
| Confirm dialog | Confirmation / Are you sure to delete your account? / Cancel · Yes |

## Long strings (clamp tests)

- "Pakej Umrah Ekonomi Super 12 Hari 10 Malam dengan Penginapan Berhampiran Masjidil Haram"
- "Sumbangan Sadaqah untuk Pembinaan Telaga Air Bersih di Kawasan Pedalaman"
- Hijri date: "23 Rabi Al-Awwal 1447 H"

## Empty, offline, error

Use the copy in [patterns/empty-states.md](patterns/empty-states.md) and [patterns/states.md](patterns/states.md) so mockups match the shipped wording.
