---
name: video-prompt-maker
description: Use when creating or reviewing T2V/I2V video-generation prompts or Seed Audio 1.5 speech/SFX prompts. Not for generating media or standalone still images.
---

# Video Prompt Maker

## When to use

Use when a user asks to create, rewrite, translate, optimize, review, or troubleshoot a video-generation prompt for T2V, I2V, reference-to-video, multi-shot, storyboard-to-video, Seedance, HappyWan, Higgsfield, Veo, Kling, Sora, Runway, or another video model; also use for I2V requests with a prompt deliverable that makes an image move. Also use for Seed Audio 1.5 speech, ambience, or sound-effect prompt deliverables. Do not use for a standalone still-image prompt, video editing without a prompt deliverable, actual video or audio generation, or an informational model-spec question.

## Host and file access

This is a portable Agent Skill. It does not require Codex, a plugin, an MCP server, or a video-generation API. `agents/openai.yaml` is optional Codex UI metadata, not a runtime dependency.

Resolve `references/` and `scripts/` relative to the directory containing this loaded `SKILL.md`, not the user's project or current working directory. Read the routed references from that location. Run the validator with Python 3.10 or later (standard library only), quoting its absolute path and the UTF-8 prompt file's absolute path; `python3` or `py -3` may be the available Python command. Follow the host's execution permissions.

In an instructions-only web environment, the complete web export supplies the same files as labelled sections. Use those sections instead of filesystem paths. If a required section cannot be read, request the complete export rather than inventing its contents. If code execution is unavailable, retain every prompt rule and perform the semantic review, but label any delivered prompt an **unverified draft** outside its code block and state that deterministic validation is still required. Never claim an executed check, exact measured count, or validation pass without running it. A code-enabled host can run the bundled validator source in its sandbox.

## Non-negotiable output contract

- Always use the Seedance 2.0 house style for video prompts, including when another video model is named. Seed Audio 1.5 uses the audio-only branch in the model profiles; do not invent camera or visual instructions for audio.
- Default to English; preserve exact supplied Korean dialogue/screen text in quotation marks.
- Deliver each prompt in its own fenced code block.
- Keep each body at or below the selected model limit by both Unicode characters and UTF-16 code units.
- Include exact `[Sound] no music` once.
- Remove all generated-music cues and resolve music-centered conflicts before drafting.
- Do not promise model behavior; the contract governs the prompt text.

## Model length policy

| Target model | Maximum characters |
| --- | ---: |
| Seedance 2.0 | 3,800 |
| Seedance 2.5 | 14,000 |
| MiniMax H3 | 6,500 |
| Kling 3.0 | 8,000 |
| Kling 4.0 | 14,000 |
| HappyWan | 25,000 |
| Seed Audio 1.5 | 10,000 |

HappyWan and Seed Audio 1.5 ceilings use the provider API documentation cited in `references/model-profiles.md`, checked 2026-12-11. Earlier model ceilings remain user-defined house limits. All are enforced conservatively by both character counts above; do not call that an official Unicode counting specification. Apply a smaller confirmed host limit when present and never rely on provider-side truncation.

- When no target model is named, use the Seedance 2.0 limit.
- Treat an unlisted target model as Seedance 2.0 for length validation.
- For separate model variants, apply each variant's own limit independently.
- For one shared prompt targeting multiple models, use the smallest applicable limit; an unlisted model contributes the Seedance 2.0 default.
- Write separate video and audio prompt bodies. A shared target list mixing video and Seed Audio 1.5 is rejected; validate each body against its own target.

## Workflow

1. Resolve the model, provider, and requested output. Read the model profiles for HappyWan or Seed Audio 1.5 before drafting. Classify video T2V/I2V/reference, single/multi-shot, dialogue, or repair/compression; use the audio branch for Seed Audio 1.5. A dubbing endpoint without a text-prompt input needs configuration guidance, not an invented prompt.
2. Isolate the current request and map each reference to one responsibility.
3. For video, establish first-frame occupancy, geography, facing, gaze, contact, and continuity state only when relevant. For audio, establish sound sources, speaker roles, acoustics, and requested timing instead.
4. For video, write observable action/performance, one dominant camera movement per shot, motivated light, and relevant physical cause/effect. For audio, write audible event/delivery changes and acoustic cause/effect instead.
   For meaningful character performance in video, connect the immediate objective, dialogue/event cue, visible response, and exit state; use the acting reference for timing and scoped inhibition. In audio, keep only audible delivery and pauses.
5. Compile video in the single semantic order: subject/motion; environment/spatial state/light; performance/physics; camera/composition; one consolidated visual style clause; dialogue/non-musical sound; constraints/continuity. For Seed Audio 1.5 use the audio semantic order in the model profiles, retaining one Style clause, exact dialogue, Sound directive, and final constraints.
6. Use numbered `Shot N` blocks for multi-shot video by default. Use audio event cues for audio; exact timestamps only when required.
7. Resolve the target model, perform the semantic music review in `references/quality-check.md`, then compress and validate each prompt body with `scripts/validate_prompt.py --model "<target model>"`; omit `--model` only when the request names no model. Revise until exit status 0.

## Reference routing

- Read `references/prompt-architecture.md` for all builds.
- Read `references/model-profiles.md` for HappyWan and Seed Audio 1.5, their provider/task/input limits, and the audio-only branch.
- Read `references/acting-performance.md` for visible characters or dialogue, including cue-linked performance changes, pauses, and optional facial precision; skip its visual/facial commands for audio.
- Read `references/visual-continuity.md` for video with uploaded assets, I2V, or recurring characters/locations/props.
- Read `references/spatial-physics.md` for video with multi-character blocking, continuity, interaction, impact, liquids, cloth, or debris.
- Read `references/quality-check.md` before final delivery and for repair/compression.

## Conflict handling

- The no-music and selected model-length contracts override conflicting prompt-preservation requests.
- If exact user text alone exceeds the limit, request shortening or a split; never truncate it silently.
- If music-making is the indispensable visual premise, ask for a non-musical replacement; otherwise convert it to a silent non-performing state.
- Do not claim that the Seedance house style is an official format for another named model.
- Reject unsupported reference combinations before writing a prompt. Do not turn Seed Audio into a video generator, substitute Seedance for Seed Audio, or treat HappyHorse as a HappyWan alias.

## Delivery

- Default to the finished prompt only.
- Put requested analysis outside the prompt code block.
- Validate multiple variants independently.
