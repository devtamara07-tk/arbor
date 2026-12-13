# Arbor

**Data tree in, documents out.**

Arbor is a small proof of concept: one JSON data tree drives a document that redraws live as you change the data. Pick a document type, change a field, upload a logo, switch the language, and the page and the data tree update together. Then download the finished document as a PDF, or the data as JSON.

It is a single HTML file. No install, no server, no build step. Open `index.html` in a browser (works on a tablet too).

## What it builds

- **Test report:** choose a product, type measured values, and each row, the PASS/FAIL stamp and the overall result update by themselves. The result is calculated from the limits stored in the data.
- **Quote:** choose a customer and quantities. Subtotal, discount, total, delivery terms and validity date are calculated live.
- **Compliance checklist:** choose a target market and a product. The list changes with the market, electrical items appear only for electrical products, and one item ticks itself when the test report passes.

Documents can be shown in English or Spanish. The labels come from a dictionary, the data stays the same.

## The idea

The data tree is the single source of truth. The document is only a view of it. The same principle works for operating manuals, certificates, quotes, labels, checklists and any other document that is repeated with different data.

## Notes

- All company names, products, customers and numbers are **invented sample data**.
- The compliance lists are examples for demonstration, not legal or certification advice. Check current rules with the authority or the customer.
- Libraries loaded from a CDN: [jsPDF](https://github.com/parallax/jsPDF) (PDF export) and Google Fonts (Inter, Space Grotesk, JetBrains Mono). Everything else is plain HTML, CSS and JavaScript.
- Logos you upload stay in your browser. Nothing is sent anywhere.

## Run it

Open `index.html`, or publish the folder with GitHub Pages.
