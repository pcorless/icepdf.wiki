# System properties added or changed in 8.0

All properties are set as JVM system properties (`-Dname=value`). Defaults are the values used when the property is unset.

## Threading and performance

| Property | Default | Description |
|---|---|---|
| `org.icepdf.core.library.threadPoolCap` | `8` | Upper bound on the automatically sized render and image thread pools. When `threadPoolSize` / `imageThreadPoolSize` are not set, each pool is sized to *cores − 1*, clamped to between 2 and this cap. Each in-flight page render and image decode holds a full image buffer, so measure heap usage before raising it. |
| `org.icepdf.core.library.threadPoolSize`, `org.icepdf.core.library.imageThreadPoolSize` | *(auto)* | **Changed:** these existing properties still set the pool sizes explicitly and are honoured as given. What changed is the automatic sizing when they are unset (see `threadPoolCap`). |
| `org.icepdf.core.imageReference.downsample` | `true` | Draw an image that is shrunk on screen from a box-filtered, half-size-per-step copy of it instead of letting Java2D skip pixels. Keeps the thin strokes of scanned and fax pages readable at low zoom. Applies to every `imageReference` type; set `false` for the old point-sampled look. |
| `org.icepdf.core.imageReference.eagerDecode` | `false` | Start decoding a page's images in parallel as soon as the page is initialized, instead of waiting for the content parser to reach each image. This helps image-heavy single pages on machines with spare CPU and costs a little extra for text/vector documents. |
| `org.icepdf.core.imageCompact` | `true` | Store opaque greyscale images (common for DeviceN/Separation/DeviceGray scans) as 8-bit images, which uses a quarter of the memory with no visual change. Set `false` to disable. |
| `org.icepdf.core.imageProxy.decodeTimeoutMs` | `15000` | Safety net for a hung image decode: after this many milliseconds the page paints without the image, and the decode is retried on the next paint. |
| `org.icepdf.core.imageProxy.retryBackoffMs` | `750` | After an image decode fails for a temporary reason (for example low memory), wait this long before retrying, so the image reappears once memory frees up. |
| `org.icepdf.core.views.maxPinnedPageBuffers` | `6` | Viewer: the number of page image buffers kept strongly referenced per open document (about one screen of pages plus neighbours). Pages that scroll out of view beyond this budget release their buffers. |

## Memory and large documents

| Property | Default | Description |
|---|---|---|
| `org.icepdf.core.document.mapFile` | `true` | Memory-map a document opened from a file instead of copying it into the heap, once the file reaches `mapFileThreshold`. While the document is open, don't overwrite the file in place. On Windows the file can't be replaced until the document is disposed. Set `false` for the 7.4.x heap copy. If mapping fails, the file is copied instead. |
| `org.icepdf.core.document.mapFileThreshold` | *min(64, max heap / 16)* | Smallest file, in MB, that is memory-mapped. Smaller files are copied, which is faster for them. |
| `org.icepdf.core.images.decodeBudget` | *max heap / 4* | Memory, in MB, that the image decodes running at the same time may use together, estimated at 8 bytes per pixel. A decode that would go over the budget waits for a running decode to finish, for up to 30 seconds. Images of 4 MB or less are never held back. |
| `org.icepdf.core.images.poolBudget` | *max heap / 8* | Most decoded image data, in MB, kept in the shared image cache. Least-recently-used images are dropped first, and the most recently added image is always kept. Low-zoom (mip) copies are kept on top of this, at roughly a third more. |
| `org.icepdf.core.images.reducedDecode` | `true` | Decode a large image that is drawn smaller than its full size at the drawn resolution, averaging the pixels it drops (box filter). Applies to Flate/raw, JPEG and JPEG 2000 images, not masked or `/Indexed` images. Set `false` to always decode at full size. |
| `org.icepdf.core.images.reducedDecodeThreshold` | `16` | Smallest image, in MB once fully decoded, that `reducedDecode` applies to. |
| `org.icepdf.core.images.reducedDecodeJpxThreshold` | `4` | The same threshold for JPEG 2000 images, which skip whole resolution levels and so cost little to reduce. |
| `org.icepdf.core.fonts.systemFontCacheBudget` | *max heap / 16* | Memory, in MB, for loaded system fonts, counting each font at twice its file size. Least-recently-used fonts are released first. |

## JPEG 2000 (jpx-imageio)

JPXDecode images are decoded by jpx-imageio, which core now depends on. These properties belong to that library, so they keep its `io.github.pcorless.jpx` prefix.

| Property | Default | Description |
|---|---|---|
| `io.github.pcorless.jpx.parallelism` | *cores, at most 8* | Threads one JPEG 2000 decode may use. Every decode shares one pool, so pages decoding images side by side don't multiply the thread count. `1` turns threading off. Measured in icepdf: rendering many pages at once runs at the same speed at any setting, while one page at a time is 1.3–1.9x faster at 8 than at 1. |
| `io.github.pcorless.jpx.maxSamples` | `268435456` (2^28) | Largest image, in samples (width × height × components), that jpx-imageio will decode. A bigger image fails with an error instead of exhausting the heap. Raise it only with a heap to match: a near-limit image needs about 2.5 GB through ImageIO. |

## Transparency and rendering

| Property | Default | Description |
|---|---|---|
| `org.icepdf.core.cmyk.subtractive` | `true` | Composite DeviceCMYK transparency groups in CMYK, using the true ink values, instead of converting to sRGB first. Set `false` to force the older additive sRGB path, as a fallback or for A/B comparison. |
| `org.icepdf.core.maxSmaskBufferSize` | `4096` | Largest dimension, in pixels, of the offscreen buffer used to draw a soft-masked group at full resolution. A 4096² buffer is about 67 MB. Groups larger than this are drawn directly instead of buffered. |
| `org.icepdf.core.maxScaledFormSize` | `16384` | Transparency groups whose bounding box is larger than this are treated as having an "unbounded" box and are drawn directly, not rasterized into a buffer. |
| `org.icepdf.core.blankBackdropMeanLum` | `245` | Mean luminance (0-255) above which the page behind a group counts as blank white. Over such a background, opaque lightening blend modes (ColorDodge, Screen, Overlay, ColorBurn) skip backdrop compositing, which would otherwise wash the group out. |
| `org.icepdf.core.isolationAwareRouting` | `false` | Experimental: also route isolated and knockout groups through the offscreen buffer. Off while its effect across the test corpus is measured. |
| `org.icepdf.core.glyphClip.antialias` | `true` | Give text used as a clipping path (render modes 4-7) antialiased edges: when one fill, shading or image is painted through the glyphs, the glyph outline is filled instead of used as a clip, which Java2D antialiases. Set `false` for the hard-edged clip. |
| `org.icepdf.core.stencilMask.fill` | `true` | Draw a small stencil-mask image (`/ImageMask true`, up to 4096 samples and 256 runs, plain fill colour) directly instead of through the image pipeline: no image reference, decode or cache entry per mask. A mask thinner than a device pixel is filled as whole-pixel runs, as an image mask rasterises at that size; larger ones are drawn as an image built once from the mask's bits. CAD drivers emit these by the tens of thousands. Set `false` to use the image path. |

## Text extraction and search

| Property | Default | Description |
|---|---|---|
| `org.icepdf.core.views.page.text.readingOrder` | `xycut` | Line order for text extraction and selection. `xycut` detects columns and reads each column top to bottom. `ysort` sorts all lines globally by position, which is how 7.4.x behaved. `plot` keeps the order the content stream draws text in. **Behaviour change:** the default is now column-aware. |
| `org.icepdf.core.views.page.text.preserveColumns` | — | **Removed** in 8.0, replaced by `readingOrder`. `preserveColumns=false` corresponds to `readingOrder=ysort`. |
| `org.icepdf.core.views.page.text.paragraphDetection` | `true` | Insert a blank line between detected paragraphs in extracted and copied text. |
| `org.icepdf.core.views.page.text.reflow` | `false` | Join each paragraph's wrapped lines into one line, removing hyphenation at line breaks. |
| `org.icepdf.core.views.page.text.lineEnding` | `lf` | Line separator for extracted text: `lf` or `crlf`. |
| `org.icepdf.core.views.page.text.mergeBaselines` | `true` | Merge text lines that share a baseline but were split into separate pieces back into one line. |
| `org.icepdf.core.views.page.text.collapseLetterSpacing` | `true` | Join letter-spaced runs (e.g. `S P E C I F I C A T I O N S`) back into words. |
| `org.icepdf.core.views.page.text.detectVerticalText` | `true` | Group rotated and vertical text into words and lines. Horizontal text is unaffected. Set `false` for the old one-glyph-per-line behaviour. |
| `org.icepdf.core.views.page.text.multipleSpaces` | `false` | Layout-preserving extraction: emit several spaces for wide gaps instead of one. |
| `org.icepdf.core.search.foldDiacritics` | `true` | Viewer: the default for accent-insensitive search (so `e` matches `é`) until the user changes it in the search options, after which their preference is remembered. |

## Digital signatures

| Property | Default | Description |
|---|---|---|
| `org.icepdf.core.signatures.online` | `true` | Whether signature validation may use the network: OCSP and CRL revocation checks, and downloading missing issuer certificates. Set `false` to validate offline; signatures then report revocation as not checked. The viewers can override it from their preferences. |
| `org.icepdf.core.signatures.network.connectTimeout` | `10000` | Milliseconds to wait for a connection to a revocation or certificate server (and a timestamp authority when signing). `0` waits forever. |
| `org.icepdf.core.signatures.network.readTimeout` | `15000` | Milliseconds to wait for data on an open connection. `0` waits forever, which is how a slow server could hang validation before 8.0. |

## Diagnostics

| Property | Default | Description |
|---|---|---|
| `org.icepdf.core.debug.renderExceptions` | `false` | Records exceptions that the renderer catches and recovers from, so a concurrent render can be compared against a serial one. For diagnosing threading issues; leave it off in production. |

## Font cache (no new property)

The system-font cache (`FontPropertiesManager`) is versioned as of 8.0. The first launch after upgrading rescans the system fonts once, picking up TrueType/OpenType collections (`.ttc`/`.otc`), which are now used for font substitution. After that the cache is used as before. A cache that can't be read now rebuilds itself instead of failing.

## JavaFX viewer

| Property | Default | Description |
|---|---|---|
| `org.icepdf.fx.copy.maxPages` | `250` | Most pages a single text copy may span. A larger selection reports an error instead of copying, matching the Swing viewer's select-all limit. |
