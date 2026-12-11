# Violin Buddy

An intelligent personal violin practice companion that tracks exercises and repertoire, analyses playing and posture through a microphone and webcam, and recommends what to practise next based on individual progress.

## Existing projects and tools

- [MediaPipe Holistic](https://developers.google.com/edge/mediapipe/solutions/vision/holistic_landmarker) — Real-time body, face and hand landmarks for measuring shoulder elevation, torso tilt, elbow position and wrist alignment; Apache-2.0 code.
- [MMPose / RTMPose](https://github.com/open-mmlab/mmpose) — Alternative whole-body and hand pose estimation for joint and finger tracking; Apache-2.0 code.
- [OpenCV](https://opencv.org/) — Calibration, line tracking, optical flow and custom violin/bow geometry estimation; Apache-2.0 (4.5+).
- [VioPose](https://github.com/SeongJong-Yoo/VioPose) — Violin-specific audiovisual 4D pose estimation for bowing and subtle hand movements; research code and weights with non-commercial/research-use and redistribution restrictions.
- [VioDat](https://www.snehesh.com/viodat/) — Calibrated violin video, audio and 3D motion-capture dataset for evaluating movement tracking; access by request, restricted research use.
- [String Performance](https://github.com/Yitongishere/string_performance) — Research pipeline for human pose, instrument keypoints, bow detection, line tracking, pitch and playing position using TAPIR, YOLO, DeepLSD and CREPE; multiview/GPU-oriented, licensing and missing components require review.
- [ViolinTech](https://github.com/czh045/ViolinTech) — Audio and pose-based classification of pizzicato, stopped bowing, vibrato, double stops, spiccato and plain playing; experimental, not performance grading; licence unclear.
- [SyncViolinist](https://github.com/Kakanat/SyncViolinist) — Audio-conditioned violin motion generation with bowing and fingering representations; research reference, model/data access by request.
- [Violin Fingering Generation / TNUA](https://github.com/Tsung-Ping/Violin-Fingering-Generation) — Annotated string, finger and playing-position information for fingering recommendations; dataset licence requires clarification.
- [EEP Dataset](https://www.upf.edu/web/mtg/eep) — Aligned string-quartet audio, motion capture and bowing descriptors for multimodal evaluation; restricted research data.
- [Bow Tracker](https://github.com/hathuwic/bow-tracker) — Bow position and force estimation using optical sensors and an ESP32; optional hardware research.
- [Extraction and Recognition of Violin Gestures](https://github.com/Ignasinou/TFG_Extraction_and_Recognition_of_Violin_Gestures_on_Music_Performance) — Marker-based violin and bow orientation/angle tracking with OpenCV; GPL-3.0 prototype.
- [VIBE (Visual Interface for Bowing Evaluation)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11207394/) — Sensor-based bow-angle measurement and real-time visual feedback; research precedent for validating improvement, requires inertial sensors.
- [VAIolin](https://vaiolin.ai/) — Academic webcam/microphone violin coaching project, combining posture, sound and personalised practice; research benchmark, no confirmed reusable full SDK.
- [SwiftF0](https://github.com/lars76/swift-f0) — Fast monophonic fundamental-frequency estimation for pitch and intonation tracking; MIT.
- [librosa / pYIN](https://librosa.org/doc/latest/generated/librosa.pyin.html) — Offline pitch trajectories, voiced/unvoiced detection, intonation and vibrato benchmarking, plus audio features; ISC.
- [CREPE](https://github.com/marl/crepe) — Neural monophonic pitch tracking for comparative accuracy testing; MIT code.
- [torchcrepe](https://github.com/maxrmorrison/torchcrepe) — PyTorch implementation of CREPE for neural pitch tracking and benchmarking; MIT code.
- [libf0](https://github.com/groupmm/libf0) — Implementations of YIN, pYIN, Melodia-inspired and SWIPE methods for comparing F0 estimators; MIT.
- [Essentia](https://essentia.upf.edu/documentation.html) — Onset, rhythm, tempo, loudness, attack, spectral and timbre descriptors for audio analysis; AGPLv3 or commercial licence.
- [aubio](https://github.com/aubio/aubio) — Real-time pitch, onset, beat, tempo and note-event detection; GPLv3 or later.
- [Spotify Basic Pitch](https://github.com/spotify/basic-pitch) — Audio-to-MIDI transcription for note identification and timing, especially without a known score; Apache-2.0.
- [Matchmaker](https://github.com/pymatchmaker/matchmaker) — Real-time audio/MIDI score following to associate observations with notes and passages; Apache-2.0, violin adaptation needs testing.
- [MusicXML](https://www.w3.org/2021/06/musicxml40/) — Standard score format for repertoire import, expected notes, measure IDs and passage context; score-content rights are separate.
- [Partitura](https://github.com/CPJKU/partitura) — Python library for parsing MusicXML, MIDI and MEI into symbolic score data for alignment and passage management; Apache-2.0.
- [OpenSheetMusicDisplay](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay) — Browser-native MusicXML rendering with score annotation and note highlighting; BSD-3-Clause code.
- [Verovio](https://github.com/rism-digital/verovio) — Alternative score rendering for MEI, MusicXML and other notation formats; LGPL.
- [music21](https://music21.org/music21docs/about/about.html) — Symbolic music analysis, transposition, intervals, harmony and score manipulation; BSD code, corpus rights separate.
- [FSRS / py-fsrs](https://github.com/open-spaced-repetition/py-fsrs) — Spaced repetition scheduling for reviewing exercises and repertoire passages; MIT, adaptation to motor-skill learning needs validation.
- [fsrs-rs](https://github.com/open-spaced-repetition/fsrs-rs) — Rust implementation and optimiser of FSRS, with Node bindings in the ecosystem; BSD-3-Clause.
- [pyBKT](https://github.com/CAHLR/pyBKT) — Bayesian knowledge tracing for estimating mastery of individual technical skills from practice history; MIT.
- [EduCDM](https://github.com/bigdata-ustc/EduCDM) — Cognitive diagnosis models for modelling skill mastery and exercise difficulty when sufficient practice data are available; Apache-2.0.
- [VIBEX](https://github.com/mrunal-g-ai/VIBEX) — Experimental browser-based React/TypeScript coach with Web Audio, posture tracking and LLM feedback; Apache-2.0, architecture reference rather than validated foundation.
- [Raga Coach](https://github.com/udayreddybommu-sys/Raga_Coach) — Experimental MediaPipe, WebSocket and LLM coaching pipeline with persistent skill tracking; MIT, architecture reference.
- [Avilo](https://avilo-app.com/) — Product benchmark for MusicXML import, intonation, rhythm, vibrato, shifting, weak measures and adaptive daily practice plans.
- [Corda / formerly StringAI](https://apps.apple.com/us/app/corda-violin-practice/id6801934738) — Product benchmark claiming intonation, rhythm, tone, bow angle/travel, grip and left-wrist analysis; independent accuracy and reusable components unconfirmed.
- [Postura – Violin Coach](https://apps.apple.com/us/app/postura-violin-coach/id6782740475) — Product benchmark for camera-based posture landmarks and movement feedback.
- [Trala](https://play.google.com/store/apps/details?id=com.trala.learn.violin) — Product benchmark for immediate microphone-based pitch and rhythm feedback.
- [Arietta](https://playarietta.com/) — Product benchmark for local-first repertoire and passage tracking with spaced repetition and daily review queues.
- [Modacity](https://www.modacity.co/) — Product benchmark for deliberate practice, goals, recordings, practice lists and reflection.
- [Arco](https://arco.app/) — Product benchmark for lesson recordings, transcripts, searchable teacher feedback and practice journals.
- [Better Practice](https://www.betterpracticeapp.com/) — Product benchmark for teacher assignments, practice logs, planning and repertoire maintenance.
- [Andante](https://andante.app/) — Product benchmark for session tracking, metronome, recordings, goals, journal and data export.
- [Tonic](https://www.jointonic.com/) — Product benchmark for social accountability, reminders and progress tracking across pieces and techniques.
- [Violin Lab](https://violinlab.com/) — Existing pedagogical content, technical study guides, practice menus and rubrics; link and tag personal exercise references without assuming redistribution rights.

These are exploration candidates, not validated integrations. Licensing descriptions are preliminary; check software, model weights, training data and musical content separately. Commercial applications and research prototypes are benchmarks, not assumed to expose reusable code or APIs.

## Research

- [2026-12-11 — Deep research: reusable building blocks](research/2026-12-11.md): technical inventory, licensing caveats, capability matrix, candidate modular stack, six experiments and an initial vertical slice.

Core principle: separate measurable audio/visual observations from pedagogical interpretation, and validate both before automating coaching recommendations.
