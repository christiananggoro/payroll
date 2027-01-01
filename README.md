# Payroll Receipt

A simple payroll receipt maker for small businesses. Fill in the form, attach the bank transfer proof, and get an A5 PDF to send to your employee.

It only makes receipts. It is **not** bookkeeping, payroll calculation or tax software.

## Features

- Automatic issue date
- Payroll month and year dropdowns
- Employee name: type it, or pick one you've used before
- Items for salary, shift, bonus, extra, deduction and other
- Automatic totals and grand total (deductions are subtracted)
- Bank transfer proof image included in the PDF
- A5 PDF output

## How to use

1. Open the app.
2. Enter your business name, the payroll month and the employee name.
3. Add items with their quantity and amount each.
4. Attach the transfer proof.
5. Tap **Save PDF (A5)**.

To add it to an iPhone home screen, open it in Safari, then tap **Share → Add to Home Screen**.

## Host your own copy

1. Fork this repository, or upload `index.html` to a new public one.
2. Go to **Settings → Pages**.
3. Choose **Deploy from a branch**, then `main` and `/ (root)`, and save.

## Privacy

The app has no server and does not upload what you type. Your business name and employee names are saved in your browser's local storage, so they stay on that device. Clearing browser data removes them.

Sites under the same `username.github.io` address share browser storage, so only host apps there that you trust.

PDFs contain pay details and transfer proof. Share them only with the person concerned, and don't upload them to this repository.

## Good to know

- Currency is Indonesian Rupiah (Rp), and the receipt is in English.
- An internet connection is needed to load the PDF library, [jsPDF](https://github.com/parallax/jsPDF).
- The PDF font supports Latin characters; other scripts may not display correctly.
- No payroll history is kept, so save each PDF.
