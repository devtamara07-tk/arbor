# Arbor

**Data tree in, documents out.**

**[Try it live](https://devtamara07-tk.github.io/arbor/)** · works in any browser, on a laptop or a tablet. No sign-in, no install.

Arbor is a small proof of concept: one JSON data tree drives a document that redraws live as you change the data. Pick a document type, change a field, upload a logo, switch the language, and the page and the data tree update together. Then download the finished document as a PDF, or the data as JSON.

It is a single HTML file. No server, no build step. Open `index.html` in a browser, or use the live link above.

## What it builds

- **Test report:** choose a product and type measured values. Each row, the PASS/FAIL stamp and the overall result update by themselves, calculated from the limits stored in the data.
- **Quote:** choose a customer and quantities. Subtotal, discount, total, delivery terms and validity date are calculated live.
- **Compliance checklist:** choose a target market and a product. The list changes with the market, electrical items appear only for electrical products, and one item ticks itself when the test report passes.

Documents can be shown in English or Spanish. The labels come from a dictionary, the data stays the same.

## How to try it

1. Open the live link and pick **Test report**, **Quote** or **Checklist** at the top.
2. Change a value (for example, type a pressure below the limit) and watch the document and the **Data tree** on the right update. The changed line lights up.
3. Open **Company and logo** to rename the company, change the brand color, or upload your own logo. The logo stays in your browser.
4. Press **Download PDF** or **Download data (JSON)**.

## The idea

The data tree is the single source of truth, and the document is only a view of it. The same principle works for operating manuals, certificates, quotes, labels, checklists and any other document that is repeated with different data.

## Notes

- All company names, products, customers and numbers are **invented sample data**.
- The compliance lists are examples for demonstration, not legal or certification advice. Check current rules with the authority or the customer.
- Libraries loaded from a CDN: [jsPDF](https://github.com/parallax/jsPDF) (PDF export) and Google Fonts (Inter, Space Grotesk, JetBrains Mono). Everything else is plain HTML, CSS and JavaScript.
- Logos you upload stay in your browser. Nothing is sent anywhere.
- Built with AI-assisted coding: I designed the idea and the documents, and built the page with AI tools.
