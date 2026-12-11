# Violin Buddy

An intelligent personal violin practice companion that tracks exercises and repertoire, analyses playing and posture through a microphone and webcam, and recommends what to practise next based on individual progress.

## Existing projects and tools

- [MediaPipe Holistic](https://developers.google.com/edge/mediapipe/solutions/vision/holistic_landmarker) — Body, hand and face landmark tracking for posture, shoulder elevation, elbow position and wrist alignment.
- [MMPose / RTMPose](https://github.com/open-mmlab/mmpose) — Alternative pose estimation framework with whole-body and hand models for tracking arm movements, joints and fingers.
- [VioPose](https://github.com/SeongJong-Yoo/VioPose) — Violin-specific 3D motion estimation combining video and audio, including subtle performance movements; research code and pretrained models are available, subject to non-commercial/research-use restrictions.
- [OpenCV](https://opencv.org/) — Computer vision toolkit for developing custom tracking of the violin, bow, bow angle, contact point and bow movement.
- [SwiftF0](https://swift-f0.github.io/) — Fast fundamental-frequency estimation for tracking pitch, intonation deviations and recurring tuning errors.
- [librosa / pYIN](https://librosa.org/doc/latest/generated/librosa.pyin.html) — Pitch tracking over time for detailed intonation, pitch stability and vibrato analysis.
- [Spotify Basic Pitch](https://github.com/spotify/basic-pitch) — Audio-to-MIDI transcription for identifying played notes and their timing.
- [Matchmaker](https://github.com/pymatchmaker/matchmaker) — Real-time score following to determine which notes or passages are being played and associate feedback with the score.
- [VIBEX](https://github.com/mrunal-g-ai/VIBEX) — Experimental violin analysis project to investigate as a possible reference implementation.
- [Raga Coach](https://github.com/udayreddybommu-sys/Raga_Coach) — Experimental music coaching project to investigate for audio analysis and automated feedback.
- [VAIolin](https://isr.umd.edu/news/story/nsf-funding-to-fermuumlller-muresanu-shamma-for-musical-instrument-distance-learning-using-ai) — Research into camera- and microphone-based violin coaching, covering movement, sound and personalised feedback; a reference project rather than a confirmed reusable software package.
- [VIBE (Visual Interface for Bowing Evaluation)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11207394/) — Research prototype using wearable motion sensors to track bowing angles and provide visual feedback; useful for bowing metrics and feedback design.
- [Avilo](https://avilo-app.com/) — Violin practice app for adaptive exercise planning, score-based progress tracking, intonation, vibrato and shifting; product reference.
- [String AI / Corda](https://apps.apple.com/us/app/string-ai/id6801934738) — Violin coaching app advertising audio and visual feedback on intonation, rhythm, tone, bowing and left-wrist position; product reference.
- [Postura – Violin Coach](https://apps.apple.com/nl/app/postura-violin-coach/id6782740475) — Camera-based violin posture tracking and visual review of body movements; product reference.
- [Trala](https://play.google.com/store/apps/details?id=com.trala.learn.violin) — Violin learning app offering microphone-based pitch and rhythm feedback; product reference.
- [Arietta](https://play.google.com/store/apps/details?id=com.playarietta.arietta) — Repertoire and passage tracking with spaced repetition for prioritising practice; product reference.
- [Modacity](https://www.modacity.co/) — Practice management, recordings, deliberate practice, goals and progress tracking; product reference.
- [Arco](https://arco.app/) — Music lesson recording, summaries and searchable lesson history for tracking teacher feedback and integrating it into practice; product reference.
- [Violin Lab](https://violinlab.com/) — Existing violin lessons and exercises that could inform a personal practice plan; content reference.

These are candidates for exploration, not validated integrations. Reusable libraries and research code need testing on violin recordings and licence checks; existing apps and research prototypes are included as inspiration, not assumed to expose reusable code or APIs.
