DAZLIX PHOTO — SECOND TOOLSET

Open photo.html through a static HTTP server. For local use, run python -m http.server 8000 from the supplied source folder and visit http://localhost:8000/photo.html. No dependency installation or build is required.

WORKING LOCAL TOOLS
- Rectangle/aspect-ratio crop, centered circle crop, portrait crop, resize, 2x resampling upscale, 90-degree rotations, straightening, mirror, vertical flip, and transparent/solid/mirrored canvas expansion.
- Brightness, contrast, exposure, saturation, temperature, tint, midtones, shadows, highlights, RGB balance, local auto enhancement, denoising/smoothing, sharpening, blur, vignette, grain, pixelation, color splash, grayscale, noir, sepia, vintage, warm, cool, faded, duotone, sketch, and cartoon effects.
- Border-connected color background removal, connected-color wand, erase/restore mask brushes, feathered edges, transparent output, background recoloring/replacement, and blur behind a cutout mask. These are color-selection tools, not semantic AI segmentation.
- Local rectangular repair/text cleanup using surrounding-color interpolation. Best for small distractions on simple textures. Upload-based replacement overlays, photo combinations, text, emojis, watermarks, layer positioning/opacity/rotation, borders, rounded frames.
- Static SVG source editing with active/external-content sanitization, SVG rasterization, and raster-to-vector geometric color-path tracing. Trace output contains actual SVG paths; the standard SVG photo export embeds a raster image.
- PNG, JPG, WebP, and embedded-raster SVG export. Editable photo-session JSON, automatic local drafts, comparison, reset, and up to 12 undo steps within a memory budget.
- Studio integration: open a selected image in Photo; return the edited result to that layer. Standalone edits can be added to Studio as a new image.

AI CONNECTION POINTS
Object replacement, generative fill/expansion, model-based restoration, AI text removal, anime transformation, generated headshots, face editing, AI background removal, and AI upscaling remain unavailable until a provider is connected. These are clearly labeled, and local filters are not presented as generative AI. See photo-ai-contract.txt for the working HTTP adapter and registration contract. No provider keys are bundled.

PRACTICAL LIMITS
Working images fit a 4096 px edge and 16 megapixels. Preview processing fits 1200 px; exports render at the full working size. Local upscale resamples and sharpening emphasizes existing edges; they do not reconstruct lost detail. Photo drafts stay in this browser/device. Download editable sessions for backup. Animated image input uses a single frame. Raster input decoding depends on the browser; export encoders are PNG/JPEG/WebP. Color-based removal is best with simple backgrounds; complex edges need manual masking or an AI provider. SVG source editing supports static vector markup and embedded raster images, with active content and external resources removed.

CHECKS
Verified worker-based pixel adjustments, segmentation on synthetic input, image geometry, alpha transparency, cutout masks and restore brush, photo/background overlays, local repair and enhancement, resampling, SVG source sanitization, vector-only tracing, PNG/JPG/WebP/SVG exports, editable sessions, draft persistence, desktop/mobile layout, and selected-layer Studio round trips. AI provider capabilities and request/response handling were verified against a mock backend; no live model was used.
