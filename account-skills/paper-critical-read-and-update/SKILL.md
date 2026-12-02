---
name: "paper-critical-read-and-update"
description: "Use when the user uploads or links a scientific paper: give a mobile-friendly critical summary with real caveats and internal errors, then check what has changed in the field since it was published."
---

# Critical paper read + since-publication update

Two phases. Do phase 1 right away, even if the user sends the file with no instructions. Offer phase 2 in one line at the end, and run it when they say yes.

## Phase 1: Read and summarize critically

1. **Read the whole paper.** Use `pdftotext -layout` on a working copy. Read every section (methods, figures and captions, conclusions), not just the abstract. Skip the references and strip publisher footer lines.
2. **Open with the bottom line.** Start with one or two sentences: the paper's citation (authors, year, journal) and its main finding, with the key number.
3. **What they did.** Two or three bullets in plain language. Name the data and the models.
4. **Key findings.** Use the paper's own numbers: thresholds, uncertainties, significance levels. Explain what drives each result (for example, whether the noise comes from measurement error or from the environment).
5. **Caveats worth knowing.** This section is required. Look for:
   - limitations the authors admit themselves (things left out, simplifications)
   - results that come only from models and were never checked against real data
   - **internal inconsistencies**: check the arithmetic between the text, the tables and the figure captions (for example, a multiplier that doesn't fit the stated sigma, or a sigma that differs between the text and a caption). Report each one as a likely typo, and say whether it changes the conclusions.
6. **Close with an offer.** Offer to go deeper on a section, or to check what has changed since publication if the paper is more than about a year old.

## Phase 2: What's changed since publication

1. Run at least two standard web searches at once: one for the current list or state of the paper's core topic, and one for recent discoveries. Add an extended search only if the results are thin.
2. **Go to primary sources.** Press coverage often garbles details such as dates, BCE vs CE, and event counts. For each claim that matters, track down the peer-reviewed paper, a conference abstract, or a repository record. Note which claims are confirmed and which are candidates.
3. **Look for failed replications** of anything near the detection limit. This often matters as much as new discoveries.
4. **Organize by the paper's own claims:**
   - what has been confirmed or extended
   - progress on the specific gap or goal the paper set out
   - changes in methods or reference standards
   - open disputes, such as a candidate that hasn't been confirmed by an independent method
5. End with a one-paragraph verdict linking the new evidence back to the paper's predictions.

## Style

- Mobile-friendly: lead with the answer and use short bullets. Each phase should fit in about two screens.
- No em dashes, and plain wording.
- Keep facts separate from inference. Label candidates as candidates.
- Cite web claims with the tool's citation format. Paraphrase sources and keep quotes under 15 words.
- Don't recap your steps. Never claim you verified something you didn't check.