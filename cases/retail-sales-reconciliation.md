# Retail sales reconciliation

**Case study · Data quality · Business operations**

## Context

An internal retail sales spreadsheet and a fiscal-document reporting source showed discrepancies. Treating every unmatched row as a missing document would have created a misleading exception list.

Late ingestion, weighted-product pricing and different reporting cutoffs were all important considerations in the reconciliation.

## My contribution

I worked on reviewing the reporting differences, classifying exceptions and documenting the comparison in a workbook so that earlier results could be reproduced and investigated by date and product.

The reviewed records showed that a batch of late-arriving documents and small weighted-price rounding differences explained a portion of the discrepancies. Other rows remained unresolved in that historical snapshot. I did not treat the raw difference count as a confirmed count of missing fiscal documents.

## Reconciliation approach

1. Compare records within their stated reporting windows.
2. Identify candidate matches using available product and transaction references.
3. Examine late arrivals and small price differences separately.
4. Keep ambiguous and unresolved records in an exception list for review.
5. Document the method and preserve the comparison outputs for reproducibility.

For future runs, use aligned closed periods and the same export cutoff whenever possible. Prefer a stable shared document or transaction identifier; never rely solely on price for a definitive match.

## Synthetic example

| Internal record | Reporting record | Interpretation |
| --- | --- | --- |
| DEMO-A: 100.00 | DEMO-A: 100.00 | Exact match |
| DEMO-B: 35.47 | DEMO-B: 35.50 | Price difference to investigate |
| DEMO-C: 20.00 | Appears after the first reporting cutoff | Late arrival |
| DEMO-D: 42.00 | No verified equivalent | Unresolved exception |

The figures and IDs above are fictional and illustrate classification only. They are not actual sales, fiscal records, or evidence of production accuracy.

## What I learned

The reliability of a reconciliation depends on the meaning of the records, the comparison keys, the time window, and explicit handling of exceptions. A smaller, reproducible exception list is more useful than a raw mismatch count.

**Relevant tools and practices:** spreadsheets, Metabase reporting, data reconciliation, exception analysis, data-quality checks.
