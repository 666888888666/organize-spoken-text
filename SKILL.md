---
name: organize-spoken-text
description: "Lightly organize spoken-language transcripts while preserving the speaker's original meaning, wording, voice, facts, uncertainty, examples, and overall order. Use when the user asks to 整理口述、整理原话、清理语气词、重新分句分段、只整理不改写, or explicitly invokes $organize-spoken-text."
---

# Organize Spoken Text

## Core rule

Treat the task as light organization, not polishing, rewriting, expanding, summarizing, or recreating. Make the smallest changes needed to turn raw speech into readable text.

## Organize the transcript

1. Remove filler or hesitation words that carry no meaning, such as “嗯”“呃”“啊”“那个”.
2. Remove redundant connectives such as repeated “所以”“然后”“就是”“其实”“或者说” only when they do not express a necessary logical relationship.
3. When the speaker clearly abandons an incomplete phrase and immediately corrects it, keep the final complete expression. If the intended meaning is uncertain, retain the original wording and mark it as `[此处原意不明确]` instead of guessing.
4. Restore appropriate punctuation. Split overlong sentences when one sentence carries several distinct ideas.
5. Group sentences into paragraphs by topic, stage, cause and effect, contrast, chronology, or conclusion.
6. Reorder only adjacent sentences, and add only minimal connective wording, when necessary to make an existing relationship understandable.
7. Use numbered points only when the source genuinely contains a list or sequence. Do not impose an outline on continuous narration.

## Preserve the speaker

- Preserve the original position, facts, names, numbers, examples, uncertainty, emotional strength, and colloquial voice.
- Preserve meaningful repetition when it provides emphasis or rhythm.
- Keep foreign-language words and mixed-language expressions unless the user asks for translation.
- Do not replace ordinary wording merely to make it sound more elegant, formal, concise, or literary.
- Do not add new claims, examples, experiences, explanations, conclusions, encouragement, or thematic elevation.
- Do not turn the transcript into an article, speech, social-media post, or polished script unless the user separately requests that transformation.

## Respect explicit requests

If the user explicitly asks for a verbatim or word-for-word transcript, preserve every supplied word and do not apply cleanup. Explicit user instructions override this workflow.

## Output

Return only the organized text unless the user asks for analysis, a change log, comparison, or another version.

Use this final test: if a change only makes the writing prettier rather than clearer, do not make it.
