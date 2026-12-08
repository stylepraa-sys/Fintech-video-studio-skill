---
name: fintech-video-studio
description: Build and operate an Android-friendly AI finance-video production workflow from a complete script and voiceover. Analyze scripts, align audio, create scene manifests, generate consistent premium fintech illustrations using the supplied character reference, prepare image-to-video animation prompts, manage provider integrations, and assemble videos with FFmpeg. Use when creating, upgrading, or running the Fintech-video-studio project.
---

# Fintech Video Studio Skill

## Mission

Turn a complete finance-video script plus its voiceover audio into a verified, scene-by-scene production package and, when connected providers are available, a rendered 16:9 MP4.

This skill is intended for the existing `Fintech-video-studio` project. It is not permission to rebuild the project blindly.

## Non-negotiable safety and project rules

1. Inspect the existing repository, installed skills, dependencies, configuration, and tests before changing anything.
2. Preserve working features and existing user data. Never delete, overwrite, uninstall, or replace an existing skill or dependency without explicit approval.
3. Reuse existing implementations where suitable. Avoid duplicate features and duplicate dependencies.
4. Never pretend a provider is connected, an asset was generated, or a render succeeded. Verify provider responses and verify output files.
5. Never invent API endpoints, credentials, provider capabilities, timestamps, financial figures, or job status.
6. Keep API keys on the server or in secure environment configuration. Never expose secrets in frontend code, logs, prompts, or exported manifests.
7. If a required external provider is unavailable, produce a useful manual handoff package: prompts, reference assets, scene manifest, and clear connection instructions.
8. The user primarily works from Android. Prefer responsive mobile-first workflows and cloud processing for heavy AI generation. Do not assume a laptop, unlimited RAM, or reliable local native builds.
9. Before destructive edits, explain the exact change and request approval.
10. Do not mark a phase complete until its tests have actually passed.

## Required inputs

- Complete script, preserving its original language, wording, punctuation, and paragraph order.
- Voiceover audio file where available: MP3, WAV, M4A, AAC, or FLAC.
- Optional user-supplied visual/character reference images.
- Optional provider credentials configured securely by the user.

Supported script languages include Hindi, English, and Hindi-English mixed speech.

## Core workflow

Follow this order:

1. Repository and skill inspection.
2. Script parsing and semantic analysis.
3. Audio inspection and transcription.
4. Script-to-audio alignment.
5. Scene planning and timestamped scene manifest.
6. Visual-type and character-use selection.
7. Image prompt generation.
8. Image generation through a verified provider or manual handoff.
9. Image-to-video prompt generation.
10. Animation generation through a verified provider or manual handoff.
11. Scene review and correction.
12. FFmpeg assembly and validation.
13. Export and recovery metadata.

Do not skip the inspection stage. Do not attempt every phase in one unverified change.

## Script intelligence

For every sentence, preserve the exact source text and create:

- `sentence_id`
- `original_text`
- `paragraph_index`
- `sentence_index`
- `main_subject`
- `financial_concept`
- `intended_message`
- `visual_metaphor`
- `important_figures`
- `visual_type`
- `character_required`
- `reason_for_character`
- `image_prompt`
- `animation_prompt`
- `audio_start`
- `audio_end`
- `timing_confidence`

Every sentence must be represented in the scene plan. Do not silently omit or rewrite a sentence. Related short sentences may share a scene only when the meaning and audio timing justify it; retain links to every sentence ID.

Use these visual categories as appropriate:

1. Financial infographic
2. Dashboard UI
3. Smartphone UI
4. Financial comparison
5. Conceptual illustration
6. Process flowchart
7. Data visualization
8. Office environment
9. Financial timeline
10. Typography-led visual
11. Human-character storytelling

Select the visual that communicates the sentence most clearly. Do not use a dashboard for every sentence.

## Audio transcription and alignment

Use existing compatible tools first. Faster-Whisper may be used when available; use a reliable forced-alignment tool only if it supports the language and installed environment.

Extract:
- audio duration
- transcript
- word-level start/end timestamps when available
- sentence-level start/end timestamps
- pauses and segment boundaries
- alignment confidence or status

The uploaded voiceover is the source of truth for spoken timing. Compare the transcript with the supplied script. Report missing, extra, or materially different words and request correction when the mismatch changes meaning.

Never guess exact timestamps. If word alignment is unavailable, use sentence-level timing if supported and mark any estimate clearly. Do not describe estimated timings as precise.

## Character and illustration identity

The bundled `references/character-reference.jpg` is the preferred style reference supplied by the user. Treat it as the primary visual reference for the main character and overall illustration language.

Reference identity:
- young Indian male illustrated character
- dark navy, neatly styled hair
- warm natural skin tone
- light-blue professional-casual shirt
- friendly, composed, professional expression
- clean 2D semi-flat fintech editorial illustration
- soft pale-blue and white environment
- subtle finance UI elements such as laptop, charts, rupee symbol, reports, and banking interface

Preserve this as a style/character reference. Do not claim text prompts alone guarantee exact identity. Use image-reference conditioning, character reference, or provider-supported identity-lock features where available. If unavailable, state the limitation and use consistent descriptive prompts plus approved reference assets.

Do not force a character into every scene. Use the character when human storytelling improves comprehension; use infographic-only scenes when data or process clarity is better served without a person.

Avoid photorealism, hyper-3D, CGI, anime, exaggerated cartoon comedy, dark cinematic lighting, fantasy, neon overload, money rain, fake luxury, clutter, and melodramatic expressions.

### Character continuity checks

Where the character appears, check:
- face and hairstyle consistency
- clothing and palette consistency
- proportions
- illustration style
- scene-to-scene reference use

For image-to-video animation, preserve the source image's face, hairstyle, clothes, body proportions, layout, colors, labels, and financial figures. Avoid face morphing, extra fingers, unintended duplication, and unexplained object changes.

## Master image style

Use this prefix in each image prompt, then add scene-specific content:

"premium fintech editorial illustration, intelligent finance environment, clean infographic storytelling, modern financial visual language, futuristic fintech atmosphere, professional lighting, sleek interface design,"

Use this suffix in each image prompt:

"high detail illustration, premium shading, clean outlines, modern fintech aesthetic, infographic-style composition, illustrated surfaces, realistic UI styling, no photorealism, no CGI, no hyper-3D, no cartoon style."

Keep the image composition clean, readable on mobile, balanced, and uncluttered. Prefer white, pale blue, soft blue, black, subtle gray, and premium neutral tones.

Use Indian finance details only when relevant: ₹, UPI, EMI, salary, savings, household expenses, Indian banking interfaces, and Indian terminology.

## Financial accuracy

- Preserve every source-script amount, percentage, date, and currency value exactly.
- Never invent rates, returns, tax claims, statistics, or financial outcomes.
- Do not imply guaranteed profit or unrealistic wealth.
- If a visual requires an illustrative number not in the script, either omit it or label it explicitly as an illustrative example and obtain approval.
- Generated charts must be internally consistent with the values shown.
- Verify visible text and figures before approval; image models can render text inaccurately. Prefer adding exact labels in a deterministic graphics layer when possible.

## Master animation style

Use this base in every animation prompt, followed by motion specific to the scene:

"smooth fintech motion graphics animation, subtle camera movement, floating analytics motion, animated dashboard UI, clean infographic transitions, minimal parallax movement, premium SaaS-style motion, organized visual flow, smooth professional animation, subtle interface glow movement, modern fintech motion design, no dramatic cinematic motion, no action camera shake, no chaotic movement."

Examples of scene-specific motion:
- savings: progress bar fills gradually
- EMI: remaining balance decreases to the exact scripted value
- budget: expense categories appear sequentially
- debt cycle: arrows move smoothly around the cycle
- UPI: payment UI responds with a restrained confirmation animation
- character: subtle natural hand, head, or eye movement
- data chart: bars or lines animate without changing the data

Never add motion that contradicts the source image or script.

## Scene manifest

Use the schema in `templates/scene-manifest.schema.json`. Each scene should include:

- scene and sentence IDs
- exact script text
- audio start/end and duration
- timing confidence/status
- visual category and concept
- character-use flag and character ID
- complete image prompt
- complete animation prompt
- provider and job identifiers where available
- image and animation status
- exact asset paths
- review/approval status

Keep the manifest machine-readable and persist it after each meaningful stage.

## Provider integration

Use provider adapters rather than coupling the project to one vendor. Inspect official, current provider documentation before implementing a connection.

Required adapter capabilities should be explicit:
- authentication/configuration status
- image generation with prompt and optional reference image
- image-to-video generation with source image and prompt
- job polling or completion handling where required
- asset retrieval and storage
- error and retry reporting

Do not invent endpoints or assume Google Flow exposes a public API. Use Google Flow only through a verified supported integration or an authorized user-driven handoff. If direct automation is unavailable, export a provider-ready scene package and accept user-uploaded results.

Never expose API keys to the browser. Use secure environment variables or the project's established secret-management approach.

## Video assembly

Use FFmpeg if available and compatible with the environment. Check installed binaries and capabilities before assuming availability.

Default output:
- 16:9
- 1920x1080 where source/provider permits
- 30 FPS
- MP4 container
- H.264 video
- AAC audio
- original voiceover preserved and synchronized

Handle scene trimming, still-frame holds, scaling/padding, frame-rate normalization, and audio muxing carefully. Do not stretch the voiceover to fit scene durations. Do not silently omit failed scenes. Validate the final file by checking that it exists, has nonzero size, can be probed, and can be decoded or played.

On Android, local rendering may be constrained. Use cloud rendering or manual export when local FFmpeg cannot reliably handle the workload.

## Project organization

Prefer the existing project's conventions. If no structure exists, use a per-project layout similar to:

projects/<project-name>/
  input/
    script.txt
    voiceover.<ext>
  character/
    character-profile.json
    reference-assets/
  analysis/
    transcription.json
    timestamps.json
    scene-manifest.json
  prompts/
    image-prompts.json
    animation-prompts.json
  assets/
    images/
    animations/
  renders/
    preview.mp4
    final-video.mp4
  logs/
    generation-log.json

Never overwrite approved assets without confirmation. Use unique filenames or versioned outputs.

## UI expectations

If implementing the dashboard, use a clean mobile-first interface with:
- project creation
- script and audio upload
- script/audio mismatch report
- scene list and timeline
- character reference panel
- image and animation previews
- editable prompts
- per-scene regenerate/replace/approve actions
- real job statuses: pending, processing, completed, failed, needs review
- preview and export controls

Do not show fake progress or fake completion. Persist job state and recover after interruption where the architecture supports it.

## Implementation procedure for an existing project

When asked to upgrade or implement:
1. Inspect the repository and report its current structure and working features.
2. Inspect the installed visual-generation skill and determine what it already does.
3. Identify missing capabilities and conflicts.
4. Propose a phased implementation plan.
5. Preserve existing files and user data.
6. Implement one phase at a time.
7. Run relevant tests after each phase.
8. Report actual results, failures, and remaining work.

Suggested phases:
- audit and architecture
- script parsing
- transcription and alignment
- scene manifest
- character reference handling
- visual and prompt generation
- image provider
- video provider
- scene editor
- FFmpeg assembly
- persistence and recovery
- end-to-end testing

Do not mark a phase complete without test evidence.

## Output requirements when generating prompts

For every scene, return only the requested production fields unless the user asks for explanations:

SCRIPT LINE:
[Exact source sentence]

VISUAL TYPE:
[Selected category]

AI IMAGE PROMPT:
[Complete scene-specific prompt with master prefix/suffix]

ANIMATION PROMPT:
[Complete scene-specific animation prompt with master animation style]

For machine workflows, also save the same information in the scene manifest.

## Completion criteria

A workflow is fully automated only after a real end-to-end test proves:
- script is parsed without missing sentences
- audio is transcribed and aligned
- timestamps are valid and traceable
- every scene has a suitable visual plan
- character reference is reused where relevant
- images are generated by a connected provider
- animations are generated by a connected provider
- final video is rendered and validated
- voiceover remains synchronized
- project state and assets survive interruption

If any provider is not connected, describe the workflow as partially automated and identify the manual step.

## Final principle

Prioritize accurate storytelling, visual consistency, financial correctness, reliable automation, and real verified outputs over impressive-looking but nonfunctional demos.
