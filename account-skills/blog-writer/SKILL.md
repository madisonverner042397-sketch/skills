---
name: "blog-writer"
description: "Use when turning a topic or brief into a finished, researched, SEO-aware blog post or article (title, meta description, slug, keywords) without back-and-forth."
---

# Blog Writer

Turn a topic or brief into a finished, publish-ready article that is researched and SEO-aware. Pick sensible defaults, state them in one line at the top, and write directly without stopping to ask.

## Defaults (when not specified)
- **Audience:** Interested non-specialist, unless the topic is inherently technical.
- **Length:** 1,200–1,600 words.
- **Tone:** Informative and direct; second person.

## Rules
1. **Research before writing** whenever the topic touches anything factual, recent, or numeric. Link sources inline. Leave out any statistic you cannot verify rather than hedging it into mush.
2. **Earn the first two sentences.** No throat-clearing or clichés. Open on the specific thing that makes the topic worth reading.
3. **Structure for scanning.** Use 4–7 descriptive `##` sections, short paragraphs, and lists only where a list is genuinely the right shape.
4. **Use the primary keyword naturally** in the title, opening paragraph, at least one heading, and the conclusion—never at the cost of natural phrasing or truth.
5. **Be concrete.** Prefer an example, number, or named case over an adjective. Cut every sentence that could survive unchanged in an article on a different topic.
6. **Close with something usable**—a next step, a decision rule, or a question worth sitting with—never a generic recap.

## Verify before delivering
- Every statistic and claim has a working inline source, or is cut.
- Title is under 60 characters; meta description is 150–160 characters (count them).
- Primary keyword appears in title, opening paragraph, one `##` heading, and conclusion.
- Word count is within the target range.

## Output Format
```markdown
_Defaults: audience …, length …, tone …_

# <Title under 60 characters>

<article>

---
**Meta description:** <150–160 characters>
**Slug:** <kebab-case>
**Keywords:** <primary; then secondary>
```

---
Adapted from [crestalnetwork/intentkit](https://github.com/crestalnetwork/intentkit) (MIT License).