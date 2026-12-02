---
name: "video-to-skills"
description: "Use after extracting a video, tutorial or article to find its repeatable procedures, score them, and turn the best into skill proposals with provenance."
---

# Video to Skills

Input: a video brief (from `video-knowledge-extractor`) or any tutorial content. Output: a ranked list of candidate skills plus up to 3 drafted SKILL.md proposals.

## Step 1: Mine candidates

List every repeatable thing in the source: workflows, checklists, decision rules, prompt patterns, tool usage, debugging methods, setup procedures. For each one, write:
- **Trigger:** when would someone need this?
- **Inputs:** what do they need to have?
- **Steps:** the procedure.
- **Output:** what comes out.
- **Gotchas:** warnings from the source.

## Step 2: Score (keep 4/5 or better)

| Test | Question |
|---|---|
| Repeatable | Will this come up again? |
| Non-obvious | Would an agent do it worse without the skill? |
| Actionable | Are the steps concrete? |
| Verifiable | Can you tell when it was done right? |
| Runnable here | Do the tools exist in this environment (or the user's)? |

Drop one-off facts, opinions, hype and sponsor content. Give each rejected item a one-line reason.

## Step 3: Check overlap

Compare each keeper against the skills already available. If one already covers it, propose an improvement to that skill instead of a new one.

## Step 4: Draft each SKILL.md

- Frontmatter: kebab-case `name`; `description` under about 200 characters that starts "Use when..." and names the trigger.
- Body: purpose; when to use and when not to; numbered imperative steps; required inputs; output format; gotchas; a final verification step.
- Keep it under 500 lines. Move long reference material to separate files.
- Write in your own words. Do not copy the transcript.
- End with a **Source** line: video title, channel, URL, publish date.

## Step 5: Mark provenance

Inside each draft, separate what came from the video from what you added. Flag any claim from the video that was not verified.

## Step 6: Present

1. Show a short table: candidate | score | new or improvement | one-line reason.
2. Call `propose_skills` with the top 3 at most.
3. Offer a hands-on run of the best one with `guided-skill-demo`.