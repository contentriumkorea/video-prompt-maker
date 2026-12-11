# Quality Check

## Review in this exact order

First resolve the target modality, provider, and task. For HappyWan or Seed Audio 1.5, read `model-profiles.md` and check its documented task/input limits. Apply the visual checks below to video; for audio, substitute sound-source and acoustic/event checks and omit camera, lighting, facial detail, and shot requirements. Dubbing setup without a prompt field is not a prompt body or validator pass.

1. **Intent:** Confirm the prompt produces the requested scene and deliverable rather than commentary or an actual video.
2. **Stale context:** Remove superseded details, prior variants, and assumptions that belong to earlier requests.
3. **References:** Verify every supplied `Image N`, `Video N`, and `Audio N` has one clear responsibility and no asset or tag was invented.
4. **Blocking:** Confirm relevant first-frame occupancy, position, facing, gaze, landmarks, contact, screen direction, and accumulated state.
5. **Action:** Keep one dominant observable visual event per shot with a readable cause or transition.
6. **Camera:** Keep one dominant camera movement or one locked-off instruction per shot; remove competing moves and technical rituals.
7. **Lighting:** Name a motivated light source or a clear lighting condition and keep its direction consistent unless it visibly changes.
8. **Acting:** When performance matters, connect the supported objective and cue to a visible, duration-appropriate response and exit state. Check onset/peak/settling where relevant, meaningful pauses, framing visibility, and that a temporary inhibition ends at the right cue. Carry the exit state forward; omit unnecessary acting fields or AU codes.
9. **Physics:** Retain only relevant mass, contact, inertia, friction, weight transfer, cloth, liquid, debris, or impact cues; respect stylized rules.
10. **Style:** Consolidate visual treatment into exactly one `Style:` clause after camera/composition for video, or acoustic treatment after the audio event plan for Seed Audio 1.5.
11. **Dialogue/text:** Preserve supplied Korean dialogue and screen text exactly in quotation marks, and ensure it can fit the duration.
12. **Music:** Apply the contextual policy below and keep exact `[Sound] no music` once after the Style clause.
13. **Constraints:** Keep continuity locks after the Sound line.
14. **Length:** Resolve the target model and validate the body at or below its limit by both Unicode characters and UTF-16 code units. Use Seedance 2.0 when no model is named or the named model is unlisted.

## Performance review

Acting review is semantic: distinguish one dramatic event from its small connected reactions; keep delivery directions outside exact dialogue; reject invented motivation, unseen facial details, premature or contradictory reactions, and unsupported AU mappings. The validator does not measure acting realism, cue timing, or AU compliance.

## Music-term policy

Remove generated-music language after preserving the one exact Sound directive. Reject high-confidence musical requests or structures, including `BGM`, `OST`, `soundtrack`, `background music`, instrumental/orchestral/musical scores or tracks, described song/singing/humming, melodic whistling, a band/orchestra/choir performing, a named musician playing, and audience motion synchronized to a beat or tempo. Treat Korean cues such as `배경음악`, music starting or playing, singing, instrument/band performance, and motion `박자에 맞춰` as the same conflict.

Judge terms in context, not as isolated words. `Song dynasty`, `color harmony`, `choir stalls`, `sports score`, `tracking shot`, `heartbeat`, `narrative beat`, and `pitch-black` are non-musical uses and remain valid. Replace a requested soundtrack with scene-motivated ambience or effects only when that preserves the visual premise. If performing music is indispensable to the visible action, ask for a non-musical replacement before drafting.

Treat requested singing, instrument or band performance, audience movement synchronized to a musical beat, and soundtrack or OST dependence as indispensable music-making when they define the scene. Stop and ask for a non-musical replacement before drafting; do not restage them as silent or indirectly worded performance.

## Compression priority

Preserve, in order, the core action, exact supplied dialogue or screen text, explicit reference responsibilities, spatial and state continuity, and exact Sound directive. Then preserve the single camera instruction, motivated light, and necessary performance or physical consequence. Compress or remove repeated adjectives, duplicate style clauses, secondary environment detail, redundant negative constraints, and decorative modifiers first. Never silently truncate exact text or split a required reference mapping.

## Validator

Save only the prompt body, without the surrounding code fence, as a UTF-8 text file. Locate the validator relative to the loaded `SKILL.md`, not the current project. Run with the canonical target model using absolute paths (replace the example paths with the actual locations):

```sh
python "/absolute/path/video-prompt-maker/scripts/validate_prompt.py" --model "Kling 3.0" "/absolute/path/prompt.txt"
```

Use Python 3.10 or later; no extra packages are needed. The same quoted-path command works in a shell or PowerShell; select the available Python launcher. For a web-only host without code execution, follow the unverified-draft procedure in `SKILL.md`; self-review is not an executed validator pass.

Use `Seedance 2.0` (3,800), `Seedance 2.5` (14,000), `MiniMax H3` (6,500), `Kling 3.0` (8,000), `Kling 4.0` (14,000), `HappyWan` (25,000), or `Seed Audio 1.5` (10,000). Omit `--model` only when no target model is named; an omitted or unlisted model uses Seedance 2.0. Repeat `--model` for one shared prompt targeting video models; the validator applies the smallest applicable limit. Video/audio mixtures require separate bodies and are rejected. Validate separate variants with their own model argument and check a smaller host-specific limit when present.

Exit status `0` and output `ok=true ... violations=none model=<resolved-model> max_chars=<limit> modality=<video|audio>` mean the deterministic contract passes. Exit status `1` identifies one or more prompt violations: `empty`, `unicode-length`, `utf16-length`, `sound-directive-count`, `music-language`, or `code-fence`. Exit status `2` means the input could not be read/decoded or a model list mixes audio and video targets. Fix that cause; revise actual prompt bodies and rerun until status `0`.

The validator uses only high-confidence contextual patterns. It cannot recognize every euphemism, visual performance, Korean phrasing, or indirect musical concept. Semantic music review is mandatory even after exit status `0`; never describe the validator as a guarantee that a stochastic model will emit no music.

## Boundary and guarantees

The exact `[Sound] no music` string and the counting convention are house rules, not official model syntax. The earlier model ceilings remain user-defined; the HappyWan and Seed Audio 1.5 ceilings are sourced to the specific provider APIs in `model-profiles.md`. Provider documentation does not turn the house format into native syntax. Text checks do not establish API/input compatibility, duration, source-media content, exact acting/speech/timing, or music-free video/audio output. The HappyWan audio switch mutes all sound, and Seed Audio dubbing has no text-prompt field: do not pretend either is a music-only exclusion control.
