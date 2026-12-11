# HappyWan and Seed Audio 1.5 Profiles

Checked against the primary sources below on 2026-12-11. These are provider-specific snapshots, not promises about every reseller, region, variant, or later release. Confirm the actual provider, task, and model ID when they affect the request. Recheck live official documentation if the selected service differs, a supplied limit conflicts, or a later version is requested.

## Length and identity policy

| Target | Modality | This skill's ceiling | Basis |
| --- | --- | ---: | --- |
| HappyWan | Video | 25,000 | Alibaba Cloud Model Studio prompt field |
| Seed Audio 1.5 | Audio | 10,000 | BytePlus ModelArk text prompt field |

Both official API documents describe character limits and automatic truncation beyond them. Do not allow silent truncation: compress or ask for an approved split before delivery. The validator additionally caps UTF-16 units conservatively; do not present its counting convention as the provider's official Unicode specification. Keep a lower confirmed host/UI limit when applicable. Earlier model ceilings remain unchanged user-defined limits.

HappyWan is not HappyHorse or another Wan version. Seed Audio 1.5 is not Seedance 1.5 Pro. The explicit aliases in the validator resolve spelling, not new model versions. Preserve the requested provider ID in setup guidance rather than substituting a region or model variant.

## HappyWan: video branch

### Inputs and task selection

Use the existing video house structure, English scene direction, exact supplied dialogue, and numbered shots when appropriate. State the subject, observable motion, camera, environment, reference responsibilities, and desired non-musical sound. Assign references by their real type and order: Image 1, Video 1, Audio 1.

The Alibaba Cloud API lists model IDs happywan, happywan-prime, and the region-specific happywan-prime-us. Check availability for the selected region; do not invent availability or silently substitute a variant. The generic validator entry covers HappyWan prompt writing, not service execution.

For the documented API:

- Text-to-video, image-guided video, multimodal reference generation, editing, and extension are distinct tasks. Resolve the task before drafting.
- First/last-frame inputs cannot be combined in the same request with reference-image, reference-video, or reference-audio inputs. If the request demands this combination, explain the conflict and ask which supported mode or staged workflow to use; do not silently drop an asset.
- Reference mode accepts up to 50 images, 10 videos, and 10 audio references. The reference videos together and reference audios together each have a 45-second total ceiling. Check actual supplied media; do not invent assets or count an image as a different modality.
- Generation duration is 2-45 seconds, or the API's automatic setting -1. A user-requested exact length still needs the corresponding service setting; text alone does not set it. Editing requires duration -1 and ratio adaptive in the documented API. Extension has its own direction/returned-length accounting; verify that task rather than treating every returned second as newly generated footage.

Keep these service settings outside the copy-ready prompt unless the user requests an API payload. Do not invent a negative_prompt parameter; its absence from the checked schema does not prevent plain-language exclusions in the prompt. Shot/time cues express intent, not guaranteed cut timing, identity, or continuity.

### Audio without music

When dialogue, ambience, or effects are required, describe those sounds and retain exact [Sound] no music once. The documented audio=false switch removes the entire audio track, not just music: do not use it while promising retained speech or effects. For a completely silent output requested by the user, explain the separate audio=false setting. Do not inherit music from a reference or add it through prompt expansion. Text and service settings cannot guarantee a music-free result; generated media would still need listening/QC.

## Seed Audio 1.5: audio branch

### Choose the actual task

Seed Audio 1.5 creates or separates audio. A video used as a reference supplies timing/content; a returned video with generated audio is not newly generated imagery.

The international BytePlus model ID is dola-seed-audio-1-5-261128; the Chinese Volcengine ID is doubao-seed-audio-1-5-261128. These IDs identify providers, not identical account availability. This profile's detailed input rules and text ceiling are the cited BytePlus API snapshot.

- Text/reference-based generation requires one text prompt. Supported combinations are text alone, text+audio, text+image, text+video, or text+audio+video. Up to 6 audio, 1 video, or 1 image references are documented. An image cannot be combined with audio or video in the same request. Resolve conflicting references before drafting.
- Sound separation uses one audio input plus a text instruction and can return up to 6 tracks. Request only the desired speech, ambience, or effects. Isolation can leak other sounds, including unwanted music; do not claim perfect removal.
- Video translation/dubbing does not accept a text prompt in the documented API. It uses a video and dubbing_config.target_language, optionally custom_subtitle. Return configuration guidance instead of a fabricated prompt body or validation pass. Never insert the Sound directive into subtitle text, invent a no_music API parameter, or rewrite locked dialogue through automatic translation. Exact approved target wording needs the supported subtitle-based path, with timing checked.
- The BytePlus tutorial documents up to 6 minutes per generation/dubbing request, and up to 6 minutes per separated track. Ask for a supported split when needed rather than promising an oversized request.

Do not turn an audio request into a visual scene, add a camera, prescribe invisible facial AU actions, or assume an image/video reference must be supplied. Check the provider's source-language constraints when dubbing; broad multilingual generation claims do not establish every translation direction.

### Compile an audio-only prompt

Use only relevant parts in this order:

1. Desired sound sources, roles, duration, and the responsibility of each supplied reference.
2. Acoustic environment and perspective: distance, room/outdoor character, closeness, reverberation, or stereo placement only when useful.
3. Event or vocal-delivery progression. If synchronization is requested, specify speaker/event start-end cues without overlapping impossibly or exceeding the requested length.
4. One Style: clause describing audio treatment, not visual cinematography.
5. Exact supplied spoken words and language, then [Sound] no music once with the requested non-musical sounds.
6. Final Constraints: such as no added speech, preserved wording, exclusion of unrequested sources, and reference/timing boundaries.

Separate voice labels and delivery instructions from quoted speech. State that only the quoted dialogue is spoken; the Sound directive and production instructions are not narration. Preserve Korean words and punctuation exactly. Use acting guidance only for audible delivery, pauses, breath, and state changes; skip gaze, camera, light, and hidden facial commands. For ambience/SFX-only requests, do not invent a speaker or dialogue. Do not force a timestamp grid when a simple sound description is sufficient.

Natural language, an audio script, or a timeline are documented writing approaches, not mandatory native markup. Image N/Video N/Audio N and the Style/Sound/Constraints labels are this skill's conventions. Do not invent control tokens, voice-cloning handles, exact synchronization guarantees, or a dedicated negative-prompt field.

### Music exclusion and execution boundary

The official prompt guide includes a speech-only music-exclusion example, so requesting speech or non-musical sound is supported. Keep the house no-music rule even when the source guide offers broader capabilities. Do not import music, singing, humming, melodic whistling, accompaniment, or beat-based direction. Do not run an optimizer that adds musical content by default.

A dubbing endpoint without a text prompt cannot be controlled by pretending to send [Sound] no music to it. For clean-speech requirements, explain that a suitable source/verified separation and output listening are needed; do not guarantee a music-free dub or stem.

This skill writes prompts/configuration guidance only. Do not upload references, create media, run separation/dubbing, install tools, or spend credits unless that work is separately requested and authorized.

## Review boundaries

Check task and input compatibility, length, exact speech, event order, speaker roles, and requested exclusions. Run the bundled validator for each actual prompt body with its own model. Mixed video/audio target lists require separate bodies. A dubbing configuration or subtitle file is not a prompt and must not be presented as a validator pass.

The deterministic validator measures character counts, music-language patterns, the required Sound directive, and video/audio target compatibility. It does not inspect uploaded media, API payloads, durations, reference counts, exact speech preservation, audible output, or timing accuracy; those remain semantic or service/media checks.

## Primary sources

All checked 2026-12-11. Recheck changes at the actual provider before promising current service capabilities.

- [Alibaba Cloud model list](https://www.alibabacloud.com/help/en/model-studio/video-generate-edit-model): distinct HappyWan, HappyHorse, and Wan entries and available model IDs.
- [Alibaba Cloud HappyWan API](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference), displayed update 2026-12-08: prompt limit, media combinations, duration, editing settings, audio switch.
- [Alibaba Cloud HappyWan prompt guide](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-prompt-guide): scene/action/camera/reference/sound direction.
- [AlibabaCloud-Official HappyWan repository](https://github.com/AlibabaCloud-Official/HappyWan): model identity; consult the API for precise constraints rather than adopting promotional quality claims.
- [ByteDance Seed Audio 1.5 announcement](https://seed.bytedance.com/en/blog/introducing-seed-audio-1-5-audio-creation-for-professional-production), 2026-11-30: audio generation, audiovisual alignment, separation, and known limitations.
- [BytePlus audio generation API](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/generate-audio-api): international model ID, text limit, task-specific inputs, and dubbing without a prompt.
- [BytePlus Seed Audio 1.5 tutorial](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seed-audio-1-5): service duration limits and subtitle-based dubbing.
- [BytePlus Seed Audio 1.5 prompt guide](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seed-audio-1-5-prompt-guide): sound descriptions, scripts/timelines, and music exclusion.
