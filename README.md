# Kinetic Captions

**Sirf aik kaam:** audio voiceover se timed kinetic typography video. Koi image generator, social editor ya logon ki tasveer nahin.

**Live:** https://mohdsohailbaig786-lab.github.io/kinetic-captions/

## Istemaal
1. Updated Chrome/Edge mein MP3/WAV/M4A select karein ya Mic record karein. Browser codec support zaroori hai. Duration metadata ke baad nazar aati hai.
2. Small default behtar accuracy model hai. Tiny halka option hai, lekin Urdu/Roman Urdu mein ghaltiyan zyada ho sakti hain. Urdu/mixed English, Hindi ya English select karein. Recognition real-time chunks mein chalta hai; model compute ki wajah se total waqt aur lamba ho sakta hai.
3. Transcript har line: start_seconds end_seconds lafz. Text badalne se us line ki timing nahin badalti. Timings lagayein dabayein. Corrected script barabar word-count par timings rakhta hai; qareebi count (20% tak) approximate redistribution karta hai. Warning parhein; yeh forced alignment nahin.
4. Dual layer: Urdu/Arabic upar, Roman neeche. Roman box ki har line aik timed entry se match hoti hai; neeche entry140ms baad aati hai. Roman transliteration automatic nahin. Whisper Urdu aksar Urdu script mein deta hai; Roman correction khud paste karein.
5. Style, max words/chars, ratio, theme aur background chunein. Default360p-ish,24fps;16:9=640x360,9:16=360x640,1:1=360x360. 540/720 zyada resources lete hain.
6. Video+audio export,SRT/VTT. Project JSON save/dobara kholein; **audio JSON mein nahin**,original file dobara select karein. Settings localStorage mein.
7. Cancel recognition worker terminate aur export loop stop karta hai. Cancel par purana transcript rehta hai. Wake Lock best effort: screen/app foreground rakhein.

## 20 canvas2D styles
1. Word pop
2. Slide-up
3. Slide-in side
4. Typewriter reveal
5. Karaoke highlight
6. Scale emphasis punch
7. Rotate-in
8. Fade + blur-in
9. Bounce drop
10. Elastic stretch
11. Zoom punch
12. Wave float
13. Color sweep
14. Underline draw
15. Neon glow pulse
16. Letter cascade stagger
17. Glitch / shake subtle
18. Split reveal
19. Spiral / swirl-in
20. Noor glow reveal

Har style ka animated mini preview aur dual-layer support. Connected Arabic/Nastaliq letter-level split nahin: cascade whole timed words par;Roman cascade letters par. Solid/gradient/procedural rotating Islamic star tiles,optional noor glow. Emerald,navy-gold,cream,sky,custom text color. Kisi insan ki depiction/external picture nahin.

## Mixed fonts/layout
Local WOFF2 data fonts.css mein: Montserrat ExtraBold (Roman),Noto Naskh Arabic Bold,Noto Nastaliq Urdu Medium. Urdu-specific letters par Nastaliq,baqi Arabic-range par Naskh;Arabic-compatible Urdu alfaaz heuristic se Naskh le sakte hain. Browser shaping aur dominant RTL heuristic hai,full Unicode bidi line-layout engine nahin. Complex mixed-order lines,diacritics aur Nastaliq clipping preview mein check karein. Quranic matn manually verify kiye baghair publish na karein.

## Speech model aur word timing
Local Transformers.js2.17.2,ONNX WASM single thread,multilingual Whisper:
- Default Xenova/whisper-small quantized: encoder92.3MB + merged decoder157MB ≈249.3MB weights.
- Optional Xenova/whisper-tiny quantized: encoder10.1MB + merged decoder30.7MB ≈40.8MB weights.
Tokenizer/config/WASM extra. Yeh download sizes hain,peak RAM nahin;runtime memory kaafi zyada ho sakti hai.

return_timestamps:'word' requested hai. Word boundaries Whisper alignment output se;missing/invalid bounds chunk/segment duration aur adjacent boundary se **estimated**,exact phonetic forced alignment nahin. Script correction approximate.15s independent chunks,stride0: boundary words cut/repeat/miss ho sakte hain. Mixed Urdu/English within-line accuracy guaranteed nahin. Roman spelling output guaranteed nahin.

Media element + WebAudio ScriptProcessor4096,~15s PCM,16k resampling;processing ke waqt playback pause. Whole-file AudioBuffer nahin. ScriptProcessor deprecated magar compatibility ke liye use hua. Mock17s test:15.0465s aur1.8576s chunks;~0.096s tail capture nahin hua. Aakhri lafz manually check karein. **30+minute aur Redmi8 memory safety verified nahin.** Small model Redmi8 par bara RAM load hai;Tiny bhi accuracy/speed guarantee nahin. Desktop long jobs ke liye behtar.

## Export/low memory
Local Mediabunny1.66.5 + native WebCodecs: H.264/AVC video,AAC preferred;AAC encoder na ho to Opus in MP4. Opus-MP4 sab editors/phones par compatible nahin;remux/transcode zaroori ho sakta hai. Native encoder/demux/decode unavailable ho to real-time MediaRecorder fallback:MP4 agar supported,warna WebM. Fake rename nahin.

Fragmented MP4,audio chunks ke darmiyan24fps canvas frames. OPFS disk streaming preferred;disk API na ho to RAM output **60s max**. Mic/MediaRecorder disk chunks,pending writes8MB se zyada hon to safety stop. Disk quota/browser internals ki RAM guarantee nahin. Temp OPFS files overwrite hote hain;site data clear se remove. Quality,hardware aur thermal throttling speed badalte hain. Cancel par partial video publish nahin hoti.

## Offline/privacy ki sachai
HTML/CSS/app JS,Transformers JS,Mediabunny/fonts repo mein vendored. Runtime JS har session CDN se nahin chahiye. First use **Whisper weights/tokenizer Hugging Face**,ONNX WASM pinned jsDelivr endpoint se download ho sakte hain. Versioned SWv5 app shell/local files/WASM requests cache karta hai;Transformers browser cache models. Eviction/quota/failed install/private browsing/model change par internet dobara chahiye. Cold-start full offline recognition test nahin hua;PWA ka matlab model preinstalled nahin.

App ka audio upload endpoint,analytics,API key ya backend nahin. PCM sirf local worker postMessage;inference local. Model/library code remote speech API use nahin karta. Network hosts downloads par IP/request metadata dekhte hain. Dependencies pinned,licenses included;yeh independent security audit ya har browser network trace ki guarantee nahin. Sensitive audio ho to cache ke baad offline verify karein. Public repo mein personal audio nahin.

## Browser tests: tested/mock/unverified
- Fresh load20 style draw functions error-free;20 mini canvases + main. Tested error/unhandledrejection listeners empty.
- Roman/Arabic/Urdu FontFaces loaded.360px iframe (341px content after scrollbar) scrollWidth341:no horizontal overflow.
-3s synthetic tone (speech nahin),640x360,24fps:72video frames,24audio chunks;AVC+Opus MP4103473B;OPFS disk true. Native video loaded,both tracks decoder-supported,duration3.02s.
- Additional72frame exports:Slide-up77809B,Karaoke60645B,Fade+blur100690B,Cascade77739B,Noor85589B. Sizes test text/settings ke hain.
- **Mock ASR only:**17s synthetic input through actual chunk/progress loop:2chunks,intermediate→100.700ms cancel worker stop/running=false. Real Urdu speech accuracy test nahin. Tiny model ki real local inference synthetic tone par complete hui;222 repeated hallucinated entries aur out-of-range timestamps aaye. v5 guard out-of-range/empty/invalid entries reject aur overlaps clamp karta hai. Mock guard test ne out-of-range cue reject,overlap monotonic aur end duration-clamped verify kiya. Is se recognition accuracy guarantee nahin hoti.
- SRT Blob sequential cues,HH:MM:SS,mmm,mixed Arabic/Urdu/Roman verified. VTT header/timestamp format verified. Project JSON save/reload roundtrip aur localStorage settings write/read passed. Active MP4 export cancel: no new output,exporting=false,error listeners empty.
- Real MediaRecorder WebM VP9+Opus fallback encode117736B,both tracks decoder-supported;format selection test mein WebM force kiya gaya,automatic codec-failure switch simulate hua.
- Corrected dual-layer Noor,Slide-up,Cascade videos download/inspect hue:Arabic/Urdu/Roman progression aur separated Roman lines. Roman sizing/ordering overlap fix hua.140ms stagger/easing ki frame-level visual verification coarse video inspection se established nahin. Mini previews8fps aur viewport-only hain.
- **Unverified:**Redmi8,30+minute peak RAM,mic hardware,real speech accuracy/default Small model download,full offline inference,PWA installation,AAC encode (test browser lacked encoder),automatic fallback trigger,all20 final videos visually,complex bidi/Nastaliq appearance. Browser privacy masks canvas screenshots;visual verification limited. Browser-internal console warnings independently audited nahin.

## Deployment
Vanilla HTML/CSS/JS,canvas2D,no WebGL. GitHub Pages main/root. SW update ke baad purana tab close/reopen. Stale shell ho to sirf is site's data/cache clear (settings par asar hoga). Build server nahin chahiye.

## Sources/licenses
- https://huggingface.co/Xenova/whisper-small/tree/main/onnx
- https://huggingface.co/Xenova/whisper-tiny/tree/main/onnx
- https://github.com/huggingface/transformers.js/tree/2.17.2 (Apache2)
- https://mediabunny.dev/ (MPL2)
- Google Fonts Montserrat,Noto Naskh Arabic,Noto Nastaliq Urdu:SIL OFL1.1.
Full notices THIRD_PARTY_LICENSES.txt mein. Professional subtitle review ka badal nahin.
