---
name: biolib-material-brief
description: Generate or revise reader-facing Chinese material briefs for the biolib biomedical evidence library. Use when summarizing a source/article/report/policy/PDF for biolib, improving low-quality document briefs, extracting important sections, choosing source-faithful quotes, or writing biomedical significance for a document.
---

# Biolib Material Brief

## Workflow

Use this skill to produce a reader-facing document interpretation, not a catalog note.

1. Read the source text or the best available excerpt.
2. Identify the document's actual argument, structure, key evidence, and boundaries.
3. Produce the required fields:
   - `brief`: at least 500 Chinese characters, usually 500-800.
   - `importantSections`: 5-8 items, each 80-160 Chinese characters.
   - `keyQuotes`: source-faithful continuous excerpts from the original.
   - `biomedicalSignificance`: at least 250 Chinese characters, usually 250-450.
   - `tags`: 4-8 concise topic tags.
4. If source text is insufficient, say exactly what cannot be determined instead of inventing a full summary.

## Quality Rules

- Write for a reader who wants to understand the document without opening it.
- Optimize for fast triage: the reader should quickly know what the material says, whether it is worth reading, and what research, clinical, regulatory, payment, public-health, data, or industry judgment it can inform.
- Treat the core reader question as: "I want to quickly understand this content; is this material meaningful for my work, and in what way?" Answer that directly in `brief`, `importantSections`, and `biomedicalSignificance`.
- Treat the brief as a decision aid, not an archive card. After reading it, the user should know whether to spend time on the source, what part to read first, what claim or analysis it can support, and what it cannot support.
- Explain what the complete document says, which sections matter, and why it matters to biomedical research, clinical translation, regulation, payment, public health, health data, or industry.
- Make the biomedical significance specific to the document. Avoid generic claims that any biomedical document could use.
- Preserve key numbers, dates, institutions, policy instruments, diseases, products, and study methods when present.
- Do not foreground low-value bibliographic metadata such as file size, page count, ISBN, language list, or download labels unless it materially changes version identification, source reliability, or interpretation.
- Separate paraphrase from quotation. Do not present paraphrases as quotes.
- Start with the substance, not a document-label wrapper. Avoid openings like "`某机构`这份报告的主线是...", "这篇文章围绕...", "这份材料讨论...". The title already identifies the source; the brief should immediately state the argument, finding, decision, evidence, or trend.
- Do not pad the brief with generic cautions such as "阅读时应把这些数字和判断放回原文口径中理解" or "不能替代完整报告". Boundaries should be specific to the document's methods, sample, jurisdiction, evidence type, or inference limits.

## Metadata Triage

Treat source-page metadata as supporting context, not the substance of the brief.

Include metadata only when it helps the reader interpret the material:

- Version, date, issuing body, jurisdiction, or document type when they distinguish the applicable policy/method from older or competing versions.
- Scope boundaries such as "source page snapshot, not full report" when this limits what can be concluded.
- Core quantitative targets or institutional commitments that are part of the document's argument.

Do not spend summary space on metadata that does not change the research interpretation:

- File size, page count, ISBN, download label, language list, website navigation text, cookie text, or captured timestamp.
- Long lists of publication fields unless the user's task is bibliographic cataloging.
- "Title / Source URL / Final URL / Captured" blocks as a main quote unless the link provenance itself is the issue being audited.

For official publication pages, summarize the method, policy logic, evidence framework, implementation pathway, or biomedical decision relevance first. Mention that the source is a page snapshot only as a boundary, not as the main story. Do not turn the brief into a list of page facts such as page count, ISBN, file size, download size, editor, captured time, or URL fields.

## Fast Triage Test

Before accepting a brief, ask whether a domain reader can answer these questions within about one minute:

- What does the material actually argue, document, measure, or decide?
- Which parts are worth reading first?
- Is this material useful for a biomedical, clinical, regulatory, reimbursement, public-health, data-governance, or industry analysis?
- What concrete judgment can the reader make after reading this brief: read now, save for a specific use, or skip?
- What should not be inferred from it?

If the answer is mostly "where the file came from", "how large it is", "which URL was captured", or "what metadata fields were present", rewrite it. Provenance belongs in boundary notes, not in the main reading experience.

## Quote Rules

For `keyQuotes`, quote only continuous original text:

- Use one sentence or adjacent sentences from the original.
- Prefer 60-180 Chinese characters when possible.
- Do not use short keyword fragments such as "预防为主" by themselves.
- Do not rewrite, compress, translate, or polish quoted text.
- Include `section` and `whyQuote` for each quote.
- Pick quotes that support the document's main thesis, target indicators, methods, institutional logic, or biomedical significance.

## Prohibited Language

Do not write internal workflow or filing language in reader-facing fields:

- `适合作为...材料`
- `可支撑`
- `补强`
- `节点`
- `资料库`
- `01/02维度`
- `打开原文`
- `写作时`
- `待补`
- `背景事实或案例材料`

## Output Template

Use the JSON shape and examples in [references/output-template.md](references/output-template.md) when producing or revising a brief.
