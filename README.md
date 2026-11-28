# Bayan Video Studio

Text-only Urdu bayan video studio for Fikr_e_Akhirat_77. Respectful text-first videos; optional JPG/PNG backgrounds. Do not use human figures.

Live: https://mohdsohailbaig786-lab.github.io/bayan-video-studio/

## Istemaal
1. MP3/WAV select karein. Waveform-like progress decoration indicates playback; it is not a measured audio waveform.
2. Lafz pehchanein: Whisper Small quantized default, Tiny optional. Worker processes 15-second chunks in browser. Cancel terminates the worker. Model/runtime downloads need internet. Urdu transcription needs manual review.
3. Transcript uses start end text per line. Text-only edits preserve timing. Dual layer requires manually supplied Roman Urdu, one line per timed entry.
4. Bayan ka naqsha: Hook intro, Baab ka card, Sawal ka card. Add timestamp mm:ss, duration 5–15 seconds and text. Card jorein saves it. Dekhein or Jhalak dekhein animates a live preview. Hataein removes it. Cards overlay audio at original timestamps; no silent intro is prepended. Latest-started card wins overlaps.
5. Six styles: Noor chamak, Lafz ba lafz, Khaas lafz, Narm numood, Purzor, Saada. Comma-separated Khaas lafz selects emphasized keywords. Connected Urdu text is never split into letters.
6. Backgrounds: solid dark, emerald gradient, Islamic star tiles (static or drifting), noor particles.
7. 16:9, 9:16, 1:1; default 360p, optional 540p/720p. Full audio by default; Chuna hua hissa export karein enables range. Pehle 60 second test chooses 00:00–01:00, clamped to audio duration.
8. Video + audio export: WebCodecs/Mediabunny H.264 MP4; AAC preferred, Opus if needed. Browser-supported MediaRecorder MP4/WebM fallback, never fake-renamed. Disk streaming when available; RAM fallback limited to 60s. SRT/VTT are clipped to range and rebased to zero.
9. Project save / Project kholein: JSON includes transcript, timing, captions, Roman text, timeline and settings; original audio must be reselected. Do not load untrusted projects.

## Offline and privacy
PWA cache bayan-video-studio-v1 stores application shell, vendored embedded Urdu/Arabic/Roman fonts, worker and runtime. Model/ONNX first-download and browser support remain required for recognition. Audio is processed locally, not uploaded by this app. Model/runtime hosts see ordinary network requests. Long-form exports on low-memory Android are not device-verified; test short clips first.

## Attribution
Adapted from the owner's kinetic-captions app, including explicit WhisperForConditionalGeneration loader fix, streaming recognition and export. Vendored fonts are data URLs inside fonts.css, copied without changes. Dependencies and font terms remain in THIRD_PARTY_LICENSES.txt. No new external libraries.


## v2.0 — long-audio recovery and image backgrounds
- IndexedDB stores timed words and range progress after every completed 15-second ASR chunk. Reload: reselect the exact audio, same model/language, then use the Roman Urdu resume button. SHA-256 verifies the audio. Browser storage can be cleared/evicted; save project backups.
- Tukra mode replaces only the chosen source-time interval, preserving other transcript entries at absolute times.
- Decode once at 16 kHz, mix mono in place, transfer one small chunk at a time; recycle the model worker every chunk to bound accumulated runtime memory. Device RAM limits still apply; a 32-minute Small run requires testing.
- Tasveer (Image): HTTPS/CORS direct URL or JPG/PNG upload, aspect-cover fit and 30% black overlay in the shared preview/export painter. URL is saved in project settings; uploaded files must be reselected.
- App v2 and scope-specific PWA caches prevent the temporary deployment from deleting production caches.

- Project save (.txt) exports the identical JSON schema with a text MIME type; Project kholein accepts either extension.
