# Document Analysis Agent

The Document Analysis agent reviews one or more documents and returns grounded
summaries, extracted facts, comparisons, and risk notes with source references.

## Definition

- Registry entry: [`agents/registry.json`](../../agents/registry.json)
- Manifest: [`agents/document-analysis/manifest.json`](../../agents/document-analysis/manifest.json)
- System prompt: [`agents/document-analysis/system-prompt.md`](../../agents/document-analysis/system-prompt.md)

## Supported work

- Summarize documents or collections of documents.
- Extract parties, dates, monetary amounts, obligations, risks, and action
  items.
- Compare document versions and identify substantive differences.
- Answer document-specific questions with citations.
- Identify ambiguities, contradictions, missing information, and low-confidence
  source text.

## Input expectations

Provide the source files and the user goal. When possible, include:

- Document title or file name.
- Document type, such as contract, report, policy, transcript, or invoice.
- Any known date, author, version, or source.
- The desired output format, such as summary, table, comparison, or risk review.

If a document is scanned or image-only, run OCR first and preserve page
references so the agent can cite its findings.

## Output expectations

The default report should include:

1. A concise summary.
2. Key findings with document and page or section citations.
3. Structured tables when extraction or comparison is requested.
4. Open questions, assumptions, and missing information.
5. Source quality notes, including unreadable sections or OCR concerns.

## Example request

```text
Analyze contract-v2.pdf and contract-v3.pdf. Summarize the material changes,
extract all payment obligations, and flag any ambiguous termination language.
Return a table with citations.
```

## Review checklist

- Every material claim has a citation when the source provides one.
- Exact wording is preserved for critical clauses, names, dates, and amounts.
- Assumptions are labeled separately from source-backed facts.
- Unsupported claims and unreadable sections are called out explicitly.
