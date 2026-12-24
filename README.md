# AntriCas — EV Taxi SPKLU Queue PWA

A mobile-first Progressive Web App (PWA) for managing electric taxi (EV) charging queues at SPKLU stations — designed for low-signal field operations with an *Indigo Steel* interface and zero-backend QR handoff.

- **Live App:** [antrian-greensm.vercel.app](https://antrian-greensm.vercel.app)
- **Case Study:** [nadir.my.id](https://nadir.my.id)
- **Author:** [Nadir Nahdi (@5leepy)](https://github.com/5leepy)

## Key Ideas

- **Indigo Master Call:** Prominent primary dispatch button for instant next-taxi callouts.
- **Smart Dispatch Dashboard:** Real-time visualization of 12 Nozzles (6 Dispensers) with LED status indicators (`Charging`, `Ready`, `Maintenance`).
- **7-Second Undo Safety Net:** Prevents accidental completions, cancellations, or callouts during high-tempo shifts.
- **Zero-Server QR Handoff:** Compresses and transfers the entire active queue state (`lz-string` + QR code/scanner) to the incoming shift operator's phone in seconds — works reliably even on weak cellular connections.

## Stack

- Next.js (App Router) + React + TypeScript
- Tailwind CSS + `lucide-react` + `date-fns`
- `lz-string` + `qrcode.react` + `@yudiel/react-qr-scanner`

## Local Development

```bash
npm install
npm run dev
```