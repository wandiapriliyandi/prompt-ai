# Motion — Remotion Template — Step 2: Make It Robust

Sumber: Codearia Academy — panduan gratis 'Video as Code' (https://academy.codearia.com/en/guides/video-as-code)
Diambil: 1 Des 2026 · Status: teks penuh (publik, gratis). Hak cipta prompt tetap pada kreatornya; arsip untuk pakai pribadi dengan atribusi.

## Prompt
```
Harden the template against any data. 1) Title: pick the font size with fitText from @remotion/layout-utils, but never below the minimum from limits.ts; if it still does not fit, wrap onto at most 2 lines by words, and if that is not enough either, show a clear error in the preview instead of cutting the text. 2) Chart: the scale adapts to the largest value, labels never overlap, and more bars than allowed raise an error. 3) Motion: the same ease-in-out entrance for all elements, timings from limits.ts. 4) Sound: background music from public/music.mp3 with a fade-in and fade-out, the volume set in limits.ts. Then create data/stress.json with the longest headline, the biggest numbers and the maximum number of bars, and check every scene with it.
```
