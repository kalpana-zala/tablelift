# TableLift

Convert bank statement PDFs into a clean, checked Excel workbook, or any PDF table into Excel / CSV.

**Use it here:** https://kalpana-zala.github.io/tablelift/

- Works with any bank layout: columns are found from where text sits on the page, not from a fixed list of banks.
- Bank statement mode gives a **Summary** sheet (start/end balance, total credits and debits checked against the figures printed in the PDF, totals by category) and a **Transactions** sheet (Date, Reference, Description, Full Details, Category, Debit, Credit, Balance, Status).
- Pending items highlighted in yellow in the PDF are marked *Pending*.
- Every row's balance is checked against the running total, so misread rows are flagged.
- Password-protected PDFs are supported. Scanned (image-only) PDFs need OCR first.

## Privacy

Everything runs in your own browser. PDFs are never uploaded to any server.

## Tech

Single HTML page using [PDF.js](https://mozilla.github.io/pdf.js/) for reading PDFs and [ExcelJS](https://github.com/exceljs/exceljs) for writing the workbook.

---

Developed by **Kalpana Zala**
