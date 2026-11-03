# System Properties

Every icepdf system property, grouped by area. Properties added or changed in 8.0 are marked **New in 8.0** or
**Changed in 8.0**. Defaults are the values used when a property is unset.

On this page: [Setting properties](#setting-properties) · [Images](#images) · [Encryption](#encryption) · [JPEG 2000 (jpx-imageio)](#jpeg-2000-jpx-imageio) · [Threading](#threading) · [Memory and large documents](#memory-and-large-documents) · [Caching](#caching) · [Rendering quality — screen](#rendering-quality--screen) · [Rendering quality — print](#rendering-quality--print) · [Rendering behaviour](#rendering-behaviour) · [Text extraction & reading order](#text-extraction--reading-order) · [Annotations](#annotations) · [Digital signatures](#digital-signatures) · [JavaFX viewer](#javafx-viewer) · [Diagnostics](#diagnostics) · [Deprecated / removed](#deprecated--removed)

## Setting properties

System properties can be set programmatically or on the command line:

```java
System.getProperties().put("org.icepdf.core.imageReference", "scaled");
```
```
java -Dorg.icepdf.core.imageReference=scaled ...
```

Graphics-pipeline and startup flags are read once during initialization, so set them at launch
rather than from application code.

> **Gradle / IDE note:** Gradle's `run` and `test` tasks fork a JVM that does **not** inherit
> the daemon's system properties. If a flag "works from `java -jar` but not in the IDE," check
> *Settings → Build Tools → Gradle → "Build and run using"* — if it's set to *Gradle*, the flag
> must be forwarded explicitly. `viewer/viewer-awt/build.gradle` forwards an allowlist of prefixes
> (`org.icepdf.`, `sun.java2d.`, `sun.awt.`, `awt.`, `swing.`, `javax.swing.`).

## Images

The rendering core by default will preserve image quality and draw images as they were intended by the original author. The only exception to this rule will occur if the JVM does not have enough memory to load an image, at which time the rendering core will try to compensate by scaling the image to a smaller size in an attempt to display the image using a smaller memory foot print.

The imaging core can be configured to scale images. Image scaling in some cases can reduce the amount of memory used by the rendering core but can also results in a lose of image quality. The following table describes the three different types of images scaling available in the imaging core.

Image handling in icepdf is pluggable via a *reference type* selected at startup. The active type is chosen with `org.icepdf.core.imageReference` and must be set on the JVM **before the first page renders** (the factory reads it in a static initializer). An unknown value logs a warning and falls back to `default`.

### Image reference type (`org.icepdf.core.imageReference`)

| Value | Behaviour |
|-------|-----------|
| `default` | `ImageStreamReference` — no scaling; image decoded at native resolution. **(Default)** |
| `scaled` | Downscales large images to save memory. Width ≤ 1000 px: unscaled; 1000–1500 px: ×0.75; > 1500 px: ×0.5. |
| `mipmap` | Builds a series of progressively half-scaled images (down to ~20 px) and picks the nearest level for the current zoom. |
| `smoothScaled` | Trilinear scaling with a custom black-and-white path; softens edges and improves readability of CCITT fax / scanned images. |
| `blurred` | Applies a light box blur to large images to smooth harsh scan artifacts. |

### Per-type tuning properties

These refine the behaviour of the non-default reference types. Defaults reflect the current source.

| Property | Default | Applies to | Description |
|----------|--------:|------------|-------------|
| `org.icepdf.core.imageReference.smoothscaled.maxwidth` | `7000` | `smoothScaled` | Max source width (px) eligible for smooth scaling. |
| `org.icepdf.core.imageReference.smoothscaled.maxheight` | `7000` | `smoothScaled` | Max source height (px) eligible for smooth scaling. |
| `org.icepdf.core.imageReference.blurred.dimension` | `3` | `blurred` | Box-blur kernel size (N×N). |
| `org.icepdf.core.imageReference.blurred.minwidth` | `1800` | `blurred` | Minimum image width (px) before blurring is applied. |
| `org.icepdf.core.imageReference.blurred.minheight` | `2200` | `blurred` | Minimum image height (px) before blurring is applied. |

### Decode / proxy behaviour

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.imageProxy` | `true` | Decode images on a background thread (proxy). Set `false` to decode inline. |
| `org.icepdf.core.imageReference.eagerDecode` | `false` | Pre-decode page images ahead of the content parser rather than lazily. |

### Image pool

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.views.imagePoolEnabled` | `true` | Enables the weak-reference cache of decoded `BufferedImage`s shared across views. Set `false` to disable pooling entirely. |

> **Note:** `org.icepdf.core.views.imagePoolSize` is **no longer functional**. It survives only in code comments; no code reads it. Remove it from any configuration — it is silently ignored.

### Image mask scaling (memory-constrained systems)

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.imageMaskScale.quality` | `true` | High-quality mask scaling. Set `false` to trade quality for lower memory use. |
| `org.icepdf.core.imageMaskScale.width` | `7500` | Max mask width (px) before scaling kicks in. |
| `org.icepdf.core.imageMaskScale.height` | `7500` | Max mask height (px) before scaling kicks in. |
| `org.icepdf.core.maxSmaskImageSize` | `2000` | Max dimension (px) for soft-mask / transparency-group buffers before the group is rasterized at reduced scale. |

---

### Other image properties

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.imageProxy` | `true` | Decode images on a background thread. Set `false` to decode inline. |
| `org.icepdf.core.imageReference.eagerDecode` | `false` | **New in 8.0.** Start decoding a page's images in parallel as soon as the page is initialized, instead of waiting for the content parser to reach each image. This helps image-heavy single pages on machines with spare CPU and costs a little extra for text/vector documents. |
| `org.icepdf.core.imagedecoder.imageio.caching.enabled` | `false` | Enables ImageIO disk caching during decode. |
| `org.icepdf.core.imageDrawCmd.scale.enabled` | `false` | Enables draw-time downscaling of oversized images. |
| `org.icepdf.core.ccittfax.checkParentBlackIs1` | `false` | Honour a parent resource's `BlackIs1` when a CCITT fax stream omits it. |
| `org.icepdf.core.imageReference.downsample` | `true` | **New in 8.0.** Draw an image that is shrunk on screen from a box-filtered, half-size-per-step copy of it instead of letting Java2D skip pixels. Keeps the thin strokes of scanned and fax pages readable at low zoom. Applies to every `imageReference` type; set `false` for the old point-sampled look. |
| `org.icepdf.core.imageCompact` | `true` | **New in 8.0.** Store opaque greyscale images (common for DeviceN/Separation/DeviceGray scans) as 8-bit images, which uses a quarter of the memory with no visual change. Set `false` to disable. |
| `org.icepdf.core.imageProxy.decodeTimeoutMs` | `15000` | **New in 8.0.** Safety net for a hung image decode: after this many milliseconds the page paints without the image, and the decode is retried on the next paint. |
| `org.icepdf.core.imageProxy.retryBackoffMs` | `750` | **New in 8.0.** After an image decode fails for a temporary reason (for example low memory), wait this long before retrying, so the image reappears once memory frees up. |

## Encryption

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.security.jceProvider` | `org.bouncycastle.jce.provider.BouncyCastleProvider` | JCE security provider class used for decryption. |

## JPEG 2000 (jpx-imageio)

JPXDecode images are decoded by jpx-imageio, which core now depends on. These properties belong to that library, so they keep its `io.github.pcorless.jpx` prefix.

| Property | Default | Description |
|---|---|---|
| `io.github.pcorless.jpx.parallelism` | *cores, at most 8* | **New in 8.0.** Threads one JPEG 2000 decode may use. Every decode shares one pool, so pages decoding images side by side don't multiply the thread count. `1` turns threading off. Measured in icepdf: rendering many pages at once runs at the same speed at any setting, while one page at a time is 1.3–1.9x faster at 8 than at 1. |
| `io.github.pcorless.jpx.maxSamples` | `268435456` (2^28) | **New in 8.0.** Largest image, in samples (width × height × components), that jpx-imageio will decode. A bigger image fails with an error instead of exhausting the heap. Raise it only with a heap to match: a near-limit image needs about 2.5 GB through ImageIO. |

## Threading

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.library.threadPoolSize`, `org.icepdf.core.library.imageThreadPoolSize` | *(auto)* | **Changed in 8.0:** these existing properties still set the pool sizes explicitly and are honoured as given. What changed is the automatic sizing when they are unset (see `threadPoolCap`). |
| `org.icepdf.core.library.imageThreadPoolSize` | *(derived: CPUs − 1)* | Dedicated image-decode thread pool size. |
| `org.icepdf.core.library.threadPoolCap` | `8` | **New in 8.0.** Upper bound on the automatically sized render and image thread pools. When `threadPoolSize` / `imageThreadPoolSize` are not set, each pool is sized to *cores − 1*, clamped to between 2 and this cap. Each in-flight page render and image decode holds a full image buffer, so measure heap usage before raising it. |
| `org.icepdf.core.views.maxPinnedPageBuffers` | `6` | **New in 8.0.** Viewer: the number of page image buffers kept strongly referenced per open document (about one screen of pages plus neighbours). Pages that scroll out of view beyond this budget release their buffers. |

## Memory and large documents

| Property | Default | Description |
|---|---|---|
| `org.icepdf.core.document.mapFile` | `true` | **New in 8.0.** Memory-map a document opened from a file instead of copying it into the heap, once the file reaches `mapFileThreshold`. While the document is open, don't overwrite the file in place. On Windows the file can't be replaced until the document is disposed. Set `false` for the 7.4.x heap copy. If mapping fails, the file is copied instead. |
| `org.icepdf.core.document.mapFileThreshold` | *min(64, max heap / 16)* | **New in 8.0.** Smallest file, in MB, that is memory-mapped. Smaller files are copied, which is faster for them. |
| `org.icepdf.core.images.decodeBudget` | *max heap / 4* | **New in 8.0.** Memory, in MB, that the image decodes running at the same time may use together, estimated at 8 bytes per pixel. A decode that would go over the budget waits for a running decode to finish, for up to 30 seconds. Images of 4 MB or less are never held back. |
| `org.icepdf.core.images.poolBudget` | *max heap / 8* | **New in 8.0.** Most decoded image data, in MB, kept in the shared image cache. Least-recently-used images are dropped first, and the most recently added image is always kept. Low-zoom (mip) copies are kept on top of this, at roughly a third more. |
| `org.icepdf.core.images.reducedDecode` | `true` | **New in 8.0.** Decode a large image that is drawn smaller than its full size at the drawn resolution, averaging the pixels it drops (box filter). Applies to Flate/raw, JPEG and JPEG 2000 images, not masked or `/Indexed` images. Set `false` to always decode at full size. |
| `org.icepdf.core.images.reducedDecodeThreshold` | `16` | **New in 8.0.** Smallest image, in MB once fully decoded, that `reducedDecode` applies to. |
| `org.icepdf.core.images.reducedDecodeJpxThreshold` | `4` | **New in 8.0.** The same threshold for JPEG 2000 images, which skip whole resolution levels and so cost little to reduce. |
| `org.icepdf.core.fonts.systemFontCacheBudget` | *max heap / 16* | **New in 8.0.** Memory, in MB, for loaded system fonts, counting each font at twice its file size. Least-recently-used fonts are released first. |

## Caching

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.streamcache.enabled` | `true` | Caches decompressed stream bytes. Set `false` to disable. (Formerly `filecache.enabled`.) |
| `org.icepdf.core.views.imagePoolEnabled` | `true` | Enables the decoded-image pool shared across views. |

**Font cache (changed in 8.0, no new property):** The system-font cache (`FontPropertiesManager`) is versioned as of 8.0. The first launch after upgrading rescans the system fonts once, picking up TrueType/OpenType collections (`.ttc`/`.otc`), which are now used for font substitution. After that the cache is used as before. A cache that can't be read now rebuilds itself instead of failing.

## Rendering quality — screen

`Dynamic: Yes` (takes effect on the next paint). Values are the corresponding
`java.awt.RenderingHints` constant names, e.g. `VALUE_ANTIALIAS_ON`.

| Property | Description |
|----------|-------------|
| `org.icepdf.core.screen.alphaInterpolation` | Alpha interpolation hint. |
| `org.icepdf.core.screen.antiAliasing` | Shape anti-aliasing hint. |
| `org.icepdf.core.screen.textAntiAliasing` | Text anti-aliasing hint. |
| `org.icepdf.core.screen.colorRender` | Color-rendering hint. |
| `org.icepdf.core.screen.dither` | Dithering hint. |
| `org.icepdf.core.screen.fractionalmetrics` | Fractional-metrics hint. |
| `org.icepdf.core.screen.interpolation` | Image interpolation hint. |
| `org.icepdf.core.screen.render` | Rendering (speed/quality) hint. |
| `org.icepdf.core.screen.stroke` | Stroke-control hint. |
| `org.icepdf.core.screen.background` | Background fill color. |

## Rendering quality — print

Same hint set as *screen*, applied to printing: `org.icepdf.core.print.alphaInterpolation`,
`.antiAliasing`, `.textAntiAliasing`, `.colorRender`, `.dither`, `.fractionalmetrics`,
`.interpolation`, `.render`, `.stroke`, `.background`. Tiling patterns additionally honour
`org.icepdf.core.tiling.antiAliasing` and `org.icepdf.core.tiling.interpolation`.

## Rendering behaviour

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.paint.disableAlpha` | `false` | Disables alpha compositing. |
| `org.icepdf.core.paint.disableClipping` | `false` | Disables clip-path application. |
| `org.icepdf.core.paint.disableBlendComposite` | `false` | Disables custom blend-mode compositing. |
| `org.icepdf.core.disableTransparencyGroup` | `false` | Disables transparency-group rasterization. |
| `org.icepdf.core.disableXObjectSMask` | `false` | Disables soft-mask handling on form XObjects. |
| `org.icepdf.core.enabledOverPrint` | `true` | Honours overprint (OP/op) in the content stream. |
| `org.icepdf.core.overpaint` | `false` | Legacy overprint approximation in the graphics state. |
| `org.icepdf.core.cmyk.subtractive` | `true` | **New in 8.0.** Composite DeviceCMYK transparency groups in CMYK, using the true ink values, instead of converting to sRGB first. Set `false` to force the older additive sRGB path, as a fallback or for A/B comparison. |
| `org.icepdf.core.cmyk.disableICCProfile` | `false` | Skips the ICC profile for CMYK conversion (naive path). |
| `org.icepdf.core.enabledFontFallback` | `false` | Substitutes a fallback font when a glyph is missing. |
| `org.icepdf.core.text.optimized` | `true` | Enables optimized text-shape handling. |
| `org.icepdf.core.strokeAdjustmentEnabled` | *(unset)* | Enables stroke-width adjustment during path painting. |
| `org.icepdf.core.views.page.progressivePaint` | `true` | Paints pages progressively as content decodes. |
| `org.icepdf.core.maxSmaskBufferSize` | `4096` | **New in 8.0.** Largest dimension, in pixels, of the offscreen buffer used to draw a soft-masked group at full resolution. A 4096² buffer is about 67 MB. Groups larger than this are drawn directly instead of buffered. |
| `org.icepdf.core.maxScaledFormSize` | `16384` | **New in 8.0.** Transparency groups whose bounding box is larger than this are treated as having an "unbounded" box and are drawn directly, not rasterized into a buffer. |
| `org.icepdf.core.blankBackdropMeanLum` | `245` | **New in 8.0.** Mean luminance (0-255) above which the page behind a group counts as blank white. Over such a background, opaque lightening blend modes (ColorDodge, Screen, Overlay, ColorBurn) skip backdrop compositing, which would otherwise wash the group out. |
| `org.icepdf.core.isolationAwareRouting` | `false` | **New in 8.0.** Experimental: also route isolated and knockout groups through the offscreen buffer. Off while its effect across the test corpus is measured. |
| `org.icepdf.core.glyphClip.antialias` | `true` | **New in 8.0.** Give text used as a clipping path (render modes 4-7) antialiased edges: when one fill, shading or image is painted through the glyphs, the glyph outline is filled instead of used as a clip, which Java2D antialiases. Set `false` for the hard-edged clip. |
| `org.icepdf.core.stencilMask.fill` | `true` | **New in 8.0.** Draw a small stencil-mask image (`/ImageMask true`, up to 4096 samples and 256 runs, plain fill colour) directly instead of through the image pipeline: no image reference, decode or cache entry per mask. A mask thinner than a device pixel is filled as whole-pixel runs, as an image mask rasterises at that size; larger ones are drawn as an image built once from the mask's bits. CAD drivers emit these by the tens of thousands. Set `false` to use the image path. |

## Text extraction & reading order

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.views.page.text.readingOrder` | `xycut` | **New in 8.0.** Line order for text extraction and selection. `xycut` detects columns and reads each column top to bottom. `ysort` sorts all lines globally by position, which is how 7.4.x behaved. `plot` keeps the order the content stream draws text in. **Behaviour change:** the default is now column-aware. |
| `org.icepdf.core.views.page.text.preserveColumns` | — | **New in 8.0.** **Removed** in 8.0, replaced by `readingOrder`. `preserveColumns=false` corresponds to `readingOrder=ysort`. |
| `org.icepdf.core.views.page.text.trim.duplicates` | `false` | Removes duplicated (overprinted) glyphs from extracted text. |
| `org.icepdf.core.views.page.text.paragraphDetection` | `true` | **New in 8.0.** Insert a blank line between detected paragraphs in extracted and copied text. |
| `org.icepdf.core.views.page.text.reflow` | `false` | **New in 8.0.** Join each paragraph's wrapped lines into one line, removing hyphenation at line breaks. |
| `org.icepdf.core.views.page.text.lineEnding` | `lf` | **New in 8.0.** Line separator for extracted text: `lf` or `crlf`. |
| `org.icepdf.core.views.page.text.mergeBaselines` | `true` | **New in 8.0.** Merge text lines that share a baseline but were split into separate pieces back into one line. |
| `org.icepdf.core.views.page.text.collapseLetterSpacing` | `true` | **New in 8.0.** Join letter-spaced runs (e.g. `S P E C I F I C A T I O N S`) back into words. |
| `org.icepdf.core.views.page.text.detectVerticalText` | `true` | **New in 8.0.** Group rotated and vertical text into words and lines. Horizontal text is unaffected. Set `false` for the old one-glyph-per-line behaviour. |
| `org.icepdf.core.views.page.text.multipleSpaces` | `false` | **New in 8.0.** Layout-preserving extraction: emit several spaces for wide gaps instead of one. |
| `org.icepdf.core.search.foldDiacritics` | `true` | **New in 8.0.** Viewer: the default for accent-insensitive search (so `e` matches `é`) until the user changes it in the search options, after which their preference is remembered. |

## Annotations

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.annotations.interactive.enabled` | `true` | Enables interactive annotation handling in the viewer. |
| `org.icepdf.core.page.annotation.privateProperty.enabled` | `false` | Exposes private annotation properties. |
| `org.icepdf.core.views.page.annotation.highlightContent.enabled` | `true` | Draws highlight-annotation content overlays. |

Annotation *appearance* colors/sizes (highlight, strike-out, ink, line, square/circle, free-text,
outline, etc.) are also configurable — these were carried over from the previous wiki revision and
their key names are unchanged; consult the source for current defaults if precise values matter.

## Digital signatures

| Property | Default | Description |
|---|---|---|
| `org.icepdf.core.signatures.online` | `true` | **New in 8.0.** Whether signature validation may use the network: OCSP and CRL revocation checks, and downloading missing issuer certificates. Set `false` to validate offline; signatures then report revocation as not checked. The viewers can override it from their preferences. |
| `org.icepdf.core.signatures.network.connectTimeout` | `10000` | **New in 8.0.** Milliseconds to wait for a connection to a revocation or certificate server (and a timestamp authority when signing). `0` waits forever. |
| `org.icepdf.core.signatures.network.readTimeout` | `15000` | **New in 8.0.** Milliseconds to wait for data on an open connection. `0` waits forever, which is how a slow server could hang validation before 8.0. |

## JavaFX viewer

| Property | Default | Description |
|---|---|---|
| `org.icepdf.fx.copy.maxPages` | `250` | **New in 8.0.** Most pages a single text copy may span. A larger selection reports an error instead of copying, matching the Swing viewer's select-all limit. |

## Diagnostics

| Property | Default | Description |
|---|---|---|
| `org.icepdf.core.debug.renderExceptions` | `false` | **New in 8.0.** Records exceptions that the renderer catches and recovers from, so a concurrent render can be compared against a serial one. For diagnosing threading issues; leave it off in production. |

## Deprecated / removed

| Flag | Status |
|------|--------|
| `org.icepdf.core.target.*` | **Renamed** to `org.icepdf.core.screen.*` / `org.icepdf.core.print.*`. |
| `org.icepdf.core.library.painterThreadPoolSize` | **Removed.** No painter pool exists. |
| `org.icepdf.core.ccittfax.jai` | **Removed.** The JAI CCITT path is gone. |
| `org.icepdf.core.awtFontLoading` | **Removed.** No longer read. |
| `org.icepdf.core.views.imagePoolSize` | **Ignored.** No longer read; use `imagePoolEnabled` instead. |
| `org.icepdf.core.filecache.enabled` | **Renamed** to `org.icepdf.core.streamcache.enabled`. The old name is a no-op. |
