# CircuitLoop

Static website for **CircuitLoop** — compliant corporate e-waste pickup, NIST SP 800-88 aligned data wiping procedures, and IT asset buyback across Ghaziabad, Noida, Greater Noida, and Delhi-NCR (executed via CPCB/SPCB-authorized recycling partners).

## On-Site Data Wiping Service

We are here to help you wipe out your data. Along with pickup and buyback, CircuitLoop provides **on-site data wiping** for your laptops, monitors and other office IT assets:

- Data is wiped at your premises, before any hardware leaves your site.
- Wiping follows the **NIST SP 800-88 Rev. 1** standard (Clear / Purge / Destroy, depending on the storage media).
- Buyback happens only after the data wipe is complete.

See `data-security.html` for the full 5-step procedure.

## Pages

- `index.html` — Main B2B landing page with Quick Buyback Estimator and WhatsApp/Email quote generator.
- `data-security.html` — Dedicated 5-step data wiping procedure, storage-type sanitization matrix (NVMe/SATA SSD, HDD, printers/MFPs, network gear, dead drives), legal/compliance notes, and FAQ.

## Quick Customization

Open `index.html` and update the `CONFIG` object inside the `<script>` tag:

```js
const CONFIG = {
  brandName: "CircuitLoop",
  whatsappNumber: "919999900000", // Country code + 10-digit number, no '+' (PLACEHOLDER)
  email: "team.circuitloop@gmail.com",
  displayPhone: "+91-9999900000", // PLACEHOLDER
  instagram: "circuitloop.in", // Instagram username, no '@'
  linkedin: "https://www.linkedin.com/company/circuitloop/",
  facebook: "" // Facebook page URL (empty = card hidden)
};
```

Also update the footer contact text in `index.html` and `data-security.html` if needed.

## Hosting

Served directly via **GitHub Pages** from the `main` branch root (`/`). Any push to `main` automatically updates the live site.
