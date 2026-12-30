# MASTERSHIT

Master material catalog for Elliott Electric / Home Depot invoice matching and daily Google Sheets encoding.

## Catalog
Upload the generated **materials.json** file into the repository root. It contains the material records, catalog-code aliases, box/item quantities, and a `catalog_index` mapping normalized codes to candidate spreadsheet row numbers.

## Matching workflow
1. Parse each invoice by exact catalog number (preserve leading zeroes and dashes).
2. Look up the code in `catalog_index`. If multiple candidates are returned, review the descriptions; do not silently choose one.
3. Use `box_items` to convert purchased quantity into the sheet's units; flag non-divisible quantities and unclear units for review.
4. Verify that the matching catalog number is still in the expected row of the selected daily sheet before writing. Row numbers are only an initial mapping and can change if the master sheet is edited.
5. Write headers to rows 1–3 (recipient/electrician, supervisor, job name) and quantities to the requested job column in one batch, then verify the results.
6. Report unmatched and ambiguous catalog items and prevent double-encoding the same invoice.

## Data care
**This repository is currently public.** Do not add confidential pricing, contacts, invoices or other private company information until visibility is changed to private.
