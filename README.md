# DukaanOS

Billing, udhaar khata, stock, GST and UPI for a kirana shop.

**Live:** https://dukaan-os-rho.vercel.app/

![DukaanOS](screenshot.png)

## What it does

- Fast billing with a barcode/type-code search, held bills and a day register
- Udhaar khata per customer, with settle-up and reminders
- Stock with low-stock flags and out-of-stock badges
- GST invoices and UPI QR on the bill
- Reconciliation and a dashboard for the day and the month
- A voice and chat assistant for adding items while billing

## Run

Open `index.html` in a browser. Nothing to install.

## Deploy

It is a static folder, so any static host works. On Vercel:

```
vercel --prod
```

## Data

- Everything lives in `localStorage` on the device. There is no server and no account.
- An optional Supabase mirror exists in the code but ships switched off (`CLOUD.enabled` false). If you turn it on, put your own project URL and anon key in the `CLOUD.cfg` block; the placeholder there is empty on purpose. An anon key is public by design, so protect your data with Row Level Security, never by hiding the key.

## Keys

- No keys are included. A Supabase anon key, if you enable the mirror, is yours to add.

## License

No license file is included yet. Ask the owner before you redistribute it.
