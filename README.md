# ReelNova AI for Android

A phone-first Android project for creating three chronological Burmese movie-recap videos from one long source video.

## Product requirements

- Import one complete 1–3 hour movie file without manual pre-cutting.
- Analyze available subtitles, source audio, and sampled visuals in bounded stages.
- Select important scenes in chronological order.
- Generate natural spoken Burmese third-person narration and Burmese voice.
- Link every narration segment to matching source timestamps and visual evidence. Scene-to-narration alignment is the highest-priority quality requirement.
- Target three MP4 recap parts, each approximately 1–2 minutes.
- Provide a Final Editor for narration, voice, subtitles, music, logo, scene order, crop, and timing.
- Show real progress, processing stages, errors, and resumable checkpoints.

## Safety and engineering constraints

- Phone-first Android experience with clear Burmese guidance and large controls.
- Prefer free-tier services and local processing where practical; do not assume unlimited free AI inference.
- Never embed API keys, passwords, tokens, signing keys, or private user data in source code or APKs.
- Process long media in bounded windows; never load the entire source video into RAM.
- Label features honestly as implemented, build-verified, or physically device-tested.
- This public repository is a build mirror. Do not add private credentials, personal data, user media, signing material, or unrelated/legacy project files.

## Current status

This repository currently contains only the Android starter app and build configuration. Full-length analysis, scene selection, Burmese narration/TTS, scene-to-voice synchronization, Final Editor, resumable progress, and three-part MP4 export are not implemented. No APK has been built or device-tested yet.
