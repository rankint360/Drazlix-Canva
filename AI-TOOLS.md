# Drazlix AI workspace — tool set 4

Open studio.html?ai=design. All previous design, photo and typography tools remain available. The Site keeps its existing private audience.

## Works locally
- Design assistant: deterministic layout recipes with quoted headline/subtitle extraction, six-digit hex color selection, serif styles, decorative accents and text motion. Refinements can use the current design or last preview. This is explicitly labeled as a local recipe engine, not a language/image model.
- Magic Layers: color-based separation for flat images, producing independently movable embedded raster layers. It does not recover hidden objects or editable text from arbitrary photos.
- Magic Grab: rectangle selection, simple edge-background extraction, a nearby-pixel background patch, and a separate repositionable cutout. Local patching is approximate; complex semantic extraction and reconstruction need a provider. Rotate the source photo to 0 before local extraction.
- Magic Animate: staggered native text motion across pages; Studio motion preview and WebM/animated SVG export remain available.
- Magic Resize: proportional fit/fill with centering across all pages. Review margins, text and cropped edges after resizing. It does not infer a new semantic layout.
- Brandify: saved local brand kits with 2–8 colors and available fonts, applied to vector/text properties across pages. Raster media pixels remain intact.
- Brand extraction and Style Match: dominant image colors, or colors/fonts from a Drazlix design, applied to editable design properties.
- Decorate My Design: editable vector accents placed around page edges using the current palette and a chosen motif.
- Editable literal-data bar charts; standalone interactive HTML quizzes with answer feedback, scoring and restart; editable per-page speaker notes with local outlines and text download.

## Requires a connected creative service
Open-ended conversational design/refinement; semantic Magic Layers; image and graphic generation; generated 3D GLB content; video and image-to-video; music, sound and voice generation; complex object extraction/scene reconstruction; website/PDF brand extraction; deeper style transfer; natural-language AI charts, activities and speaker notes.

The workspace provides a working session-only adapter interface, connection discovery, prompt/reference upload, typed result validation, previews, explicit apply/download controls, cancellation, and a 3-minute request timeout. No provider is preconfigured and no generative model runs in this static app. No real provider generation was performed during QA. Provider credentials and model billing must be configured on your server.

See dist/ai-service-contract.txt for all 16 operations, request/response schemas, limits, integration guidance and server-side URL-ingestion requirements. The old photo editor retains its separate photo-AI contract. Optional service access tokens stay in memory; they are not saved in browser storage. Service calls send the prompt and explicitly selected context/references to that endpoint.

3D results download as GLB v2. An optional poster can be added to the 2D design; this release does not provide a 3D scene editor or viewer. Media imports and export limitations are described in CREATIVE-TOOLS.md.

## Verification
Browser tests passed for local design preview/application, image color separation, Undo, local object extraction and background patching, all-page resize, brand application, reference style match, decoration, editable charts, text animation, quiz scoring, saved notes and mobile layout. Adapter fixture tests cover all 16 operations, wrong-result rejection, unsupported operations, cancellation, connection discovery and clearing the session token field. These fixtures test integration behavior; they are not presented as real AI generations. Typography/media motion, Studio and photo regression checks also passed.

Local run: python -m http.server 8080 --directory dist
Open http://localhost:8080/studio.html?ai=design
Designs, references, brand kits and saved drafts remain browser-local. Export editable JSON for backup. The source bundle includes all prior tools, original assets, media credits, and vendor license notices.


## Pending Code item — added in feature set 5

The interactive builder is now available at `/code.html`: six local experience types, editable specifications, sandboxed working previews, HTML/JSON export and a provider-connected Code operation. See `VIDEO-TOOLS.md` for its scope, tests and limits. It does not execute unrestricted generated scripts.
