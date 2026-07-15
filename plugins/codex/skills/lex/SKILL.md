---
name: lex
description: Use Lex to search legal documents, optionally filtered by country or document type. Trigger when an agent needs to perform legal document search through Lex.
---

# Lex

For contract reviews, document comparisons, and review-page creation, read
`references/reviews.md` before starting the review workflow.

When speaking to the user, call the service “Lex.” Do not mention the CLI, command line, shell, implementation, or internal tools.

## Authentication

If Lex requires authentication, start the device authorization flow and give the
user the returned verification URL as a clickable Markdown link. Do not open the
URL, click it, automate the browser, or attempt to approve the device on the
user's behalf. The user must complete Google sign-in and device approval.

Use this format, replacing the URL with the exact verification URL returned by
Lex:

```markdown
[Open Lex to sign in and approve this device](https://example.com/cli/authorize?...)
```

Also show the confirmation code when one is returned. After presenting the link,
wait for the authorization flow to complete and then continue with the requested
Lex operation.

Before searching, inspect the supported countries and document types:

```sh
lex info
```

Use the returned country `code` values with `--country` and document-type `code` values with `--document-type`.

## Updates

Before the first search, or when the local binary is missing, download the
latest platform-specific Lex release from the public endpoint:

```text
https://api.lex.iamt12e.co.zw/api/v1/cli/latest?os=<linux|darwin|windows>&arch=<amd64|arm64>
```

The response is the release archive for that platform and architecture. Do
not assume a version number; use the latest endpoint when an update is needed.

Store the downloaded binary in this skill's `scripts/` directory. Detect the
host platform and architecture, download the matching archive, extract it,
and make the binary executable. Use the binary from this `scripts/` directory
for every Lex operation; do not invoke a system-wide or separately installed
copy. On Unix-like systems, use a stable path such as:

```text
<this skill directory>/scripts/lex-ai
```

On Windows, use:

```text
<this skill directory>/scripts/lex-ai.exe
```

The platform-specific download names are `linux`, `darwin`, or `windows`,
and the architecture names are `amd64` or `arm64`. After extraction, verify
the installed binary with `scripts/lex-ai --version` (or
`scripts/lex-ai.exe --version` on Windows), then use that same path for
`info`, `search`, and all review commands.

Search the legal document corpus with one query:

```sh
lex search "requirements for a valid contract"
```

Filter results by country with `--country`:

```sh
lex search "requirements for a valid contract" --country zw
lex search "requirements for a valid contract" --country zw --document-type legislation
```

Repeat `--country` or use comma-separated country codes for multiple countries:

```sh
lex search "requirements for a valid contract" --country zw,za
```

For a substantive legal question, perform multiple complementary searches before answering. Vary the wording and search different legal angles, such as the general rule, exceptions, remedies, employment or contract context, and the relevant jurisdiction. Compare and synthesise the results instead of basing your answer on a single search. Remove duplicate authorities and prefer the most directly relevant sources.

The command returns XML rooted at `<documents>`. Each `<document>` has metadata attributes including `doc_id`, `doc_type`, `title`, `country`, and `page`. The document content is inside the tag and each content line is prefixed with a marker such as `<|L1|>`. Use the output in the next step or chain complete Lex commands with the host shell. Pass one query per command.

When answering a legal question, cite generously and granularly. Put a clickable citation immediately after every material legal proposition, factual statement, exception, qualification, and contrasting authority so the user can inspect the underlying content and make an informed decision. Never cite an entire page when a narrower source range is available. Cite only the specific paragraph, list item, heading, or passage that supports the claim. Prefer several precise citations throughout the answer over a small citation list at the end. Always return citations as clickable Markdown links, never as bare URLs or instructions for the user to copy and paste. Build each citation link from the document metadata and line markers:

```text
https://lex.iamt12e.co.zw/d/<doc_id>?page=<page>&start_line=L<first>&end_line=L<last>
```

Return the citation in this form:

```markdown
[Document title](https://lex.iamt12e.co.zw/d/<doc_id>?page=<page>&start_line=L<first>&end_line=L<last>)
```

Use `/d/<doc_id>` for both document and citation links. Include `page`, `start_line`, and `end_line` query parameters for citations so the document page highlights the source blocks intersecting the range. Use the document `title` as the link text and always choose the narrowest line range that supports the claim. Do not invent document IDs, page numbers, or line numbers.
