# The QR Studio

> Boring QR in, cute stamp out.

A privacy-first, browser-based QR code studio that turns plain QR codes into custom stamp-style artwork. Everything runs locally on your device—no uploads, no accounts, no tracking, and no backend servers.

**Live Demo:** [theqrstudio.vercel.app](https://theqrstudio.vercel.app/)

## Highlights

- **One-Click Presets:** Fast templates for Websites, WhatsApp, Instagram, YouTube, UPI, Wi-Fi, Email, Phone, and social profiles.
- **Stamp & Dot Customization:** Tune **Art**, **Dots** (`Chunky`, `Medium`, `Fine`), **Stamp**, and **Logo** controls, or drag-and-drop / paste an image directly onto the canvas.
- **Non-Destructive Editing:** Built-in **Undo / Redo** history and a **Surprise me** generator for quick exploration.
- **Print- & Web-Ready Exports:** Export as **PNG** (`1×`, `2×`, `4×`), **SVG**, copy straight to the clipboard, or generate a **Print sheet**.

## Usage

1. Open [The QR Studio](https://theqrstudio.vercel.app/).
2. Enter a URL, handle, or note (shorter inputs produce larger, cleaner modules).
3. Style the code using the **Link**, **Art**, **Dots**, **Stamp**, and **Logo** panels.
4. Export via **PNG**, **SVG**, **Copy**, or **Print sheet**.

> **Static Encoding Notice:** Payload data is embedded directly inside the QR matrix. Codes never expire, but they cannot be edited after printing.

## Privacy & Safety

- **No Data Collection:** This website does not collect, log, sell, or store personal data, links, UPI IDs, or Wi-Fi credentials.
- **100% Client-Side Processing:** QR generation, stamp styling, and exports happen directly inside your browser. Your images never leave your device.
- **Fresh Sessions:** Nothing is persisted on a server, and every visit starts clean.
- **Static QR Warning:** Because payloads are encoded inside the QR matrix itself, avoid putting sensitive secrets in codes you plan to print or share publicly.

## Architecture

- Zero-build single-file web app (`index.html`), deployed on Vercel.

## Author

Built with ❤️ by [Mayank Soni](https://github.com/mayanksoni27)
