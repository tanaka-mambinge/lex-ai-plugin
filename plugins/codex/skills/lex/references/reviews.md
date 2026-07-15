# Lex document reviews

Use this workflow when the user asks for a contract review, document review,
redline explanation, clause checklist, or comparison of two documents.

## Before writing findings

1. Identify the review type, documents, jurisdictions, and requested outcome.
2. Run `lex review templates` and use the requested template. If none is
   selected, use the built-in contract-review or comparison checklist below.
3. Run `lex info` to confirm supported countries and document types.
4. Search Lex before drafting. Search legislation, cases, and other relevant
   authorities, not only the document text.
5. Perform multiple complementary searches covering the governing rule,
   exceptions and qualifications, remedies and enforcement, jurisdiction-
   specific authorities, and issues identified in the documents.
6. Compare and synthesize the authorities. Do not base a material conclusion
   on one search result.

Preserve every source's document ID, title, country, page, and narrowest line
range while researching. Do not invent citation metadata.

## Contract review checklist

Check parties and authority, definitions, dates and conditions precedent,
obligations and performance standards, payment, termination, liability,
indemnities, confidentiality, intellectual property, dispute resolution,
governing law, missing or ambiguous terms, material risks, and recommended
actions. Relate each finding to the contract text and relevant authority.

## Document comparison checklist

Identify additions, removals, changed wording, changed obligations, changed
dates or amounts, changes to risk allocation, material legal impact, and
unresolved differences. Clearly label which document is the earlier/left
version and which is the later/right version.

## Report format

Write the final report as Markdown. Include a short executive summary, scope
and assumptions, findings grouped by issue, authority-backed analysis,
recommended actions, and a source list. Put a precise clickable citation next
to each material legal proposition. Use the normal Lex citation form:

`[Document title](https://lex.iamt12e.co.zw/d/<doc_id>?page=<page>&start_line=L<first>&end_line=L<last>)`

For comparisons, include a concise change summary and explain the practical or
legal effect of each material change.

## Create the review page

After the report is complete, persist it with:

```sh
lex review create \
  --title "Contract review" \
  --type review \
  --template <template-id> \
  --report-file review.md \
  --source '{"id":"<document-id>","title":"<document-title>","kind":"document"}'
```

For a comparison:

```sh
lex review compare \
  --title "Agreement comparison" \
  --left-file old.md \
  --right-file new.md \
  --report-file comparison.md \
  --template <template-id>
```

The report file must contain the completed Markdown report. The comparison
files identify the two source documents; the agent remains responsible for
reading them, researching the law, and writing `comparison.md`.

Return the `Review URL` printed by the command to the user. Reviews are private
and require the user's Lex web session. A review is an analysis aid and does
not replace legal advice, professional judgment, or verification of the
underlying authorities.
