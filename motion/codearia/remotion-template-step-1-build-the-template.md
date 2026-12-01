# Motion — Remotion Template — Step 1: Build the Template

Sumber: Codearia Academy — panduan gratis 'Video as Code' (https://academy.codearia.com/en/guides/video-as-code)
Diambil: 1 Des 2026 · Status: teks penuh (publik, gratis). Hak cipta prompt tetap pada kreatornya; arsip untuk pakai pribadi dengan atribusi.

## Prompt
```
Create a Remotion project in this folder for a 1080x1920 vertical video, 30 fps. Structure: src/Root.tsx registers one composition "Report"; src/Video.tsx plays three scenes in a row with <Series>: TitleScene (3 s), ChartScene (5 s), EndScene (3 s). All text and numbers come from props, described with a zod schema: title, subtitle, chart (array of {label, value}, up to 7 items), highlight, cta. Put an example in data/example.json and use it as defaultProps. Put every limit (max title length, min and max font size, max bars, scene durations) in src/limits.ts. No hardcoded text inside the scenes. When done, start the preview and tell me how to open it.
```
