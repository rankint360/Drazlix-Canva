# Dazlix Creative Studio — tool set 3

Open studio.html?creative=type through a local HTTP server. Example: python -m http.server 8080 --directory dist

## Included
- Editable curved lettering, wave/flag/twist warping, spacing, shadow, outline, hollow, neon, RGB glitch, and layered 3D extrusion.
- Fade, rise, pop, typewriter, wave, and glitch text animations, with delay, duration and looping controls.
- 66 original vector assets: UI icons, clip art, stickers, speech bubbles and procedural textures. Colors and applicable labels remain editable.
- Seven editable photo grids. Upload photos or add library photos, then fill the slots.
- A curated 17-item media starter library, local video/GIF/audio/Lottie imports, preview, credits, and audio volume/start/loop controls.
- Current-page WebM motion export with added audio, animated SVG for native text, and existing still PNG/SVG/print/JSON exports.
- Existing template, drawing, brand, generator and photo tools remain available.

## Practical limits
Styled letter-by-letter rendering supports 180 characters per text layer. Warped layouts use a single line; longer text retains ordinary text rendering. 3D lettering uses layered vector extrusion.
WebM exports the current page for 2–10 seconds, at up to 1280 px, recording in real time. Rendering speed affects frame rate. Video clips are silent; separate audio tracks supply the soundtrack. Animated SVG supports native text motion; other motion layers become poster frames and audio is omitted. Ordinary PNG/SVG exports are still images.
Lottie support uses the canvas light renderer for shape animations and embedded images. External assets/fonts, text layers, expressions and cyclic precompositions are rejected. Limits: 2 MB JSON, 2048 px, 30 seconds, 150 layers. Supported browser media imports: MP4/WebM, GIF, and browser-decodable audio; 20 MB per file, two-minute video, ten-minute audio, eight audio tracks. GIF decoding is limited to 120 frames and 40 million decoded pixels.
The media collection is a bundled starter library, not an external stock subscription or search service. Drafts, uploaded assets and saved designs are stored in this browser on this device. Export editable JSON for backup and transfer.

## Credits and licenses
Full per-asset credit, source URL and license are in dist/creative-media.json and the in-app Asset credits panel.
- Flower: Raajan Angathevar, CC0 1.0, Wikimedia Commons File:Flower_(152544041).jpeg.
- Coffee: Kurt Kaiser, CC0 1.0, Wikimedia Commons File:Coffee,_expresso.jpg.
- Blue Marble: NASA/Apollo 17 crew; public domain US government work, Wikimedia Commons File:The_Blue_Marble.jpg.
- Dazlix original decorative vectors, textures, sample GIFs, silent videos, Lottie animations, music and sound effects: permission is granted to use, copy, modify and distribute these bundled original assets in personal and commercial designs, without an attribution requirement.
- lottie-web 5.13.0, omggif 1.0.10, fix-webm-duration 1.0.6: MIT. Full license notices are retained in dist/vendor.
- Existing QR-code library and licenses remain in dist/vendor.

## Verification
Browser checks cover 35 text layout/effect combinations producing valid SVG, PNG rendering, all three motion media types producing changing frames, audio addition, grid fill, malformed asset rejection, draft reload, animated SVG generation, and a playable WebM export. Existing Studio and photo regressions are run separately.
