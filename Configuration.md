## Dependencies
The maven central repo poms take care of all the needed dependencies.  However if you are hand crafting the dependencies here is a break down of what does what. 

### Encryption and Signature Support 
```xml
<dependency>
    <groupId>org.bouncycastle</groupId>
    <artifactId>bcprov-jdk18on</artifactId>
</dependency>
<dependency>
    <groupId>org.bouncycastle</groupId>
    <artifactId>bcpkix-jdk18on</artifactId>
</dependency>
```
### Embedded Font Support
```xml
<dependency>
    <groupId>org.apache.pdfbox</groupId>
    <artifactId>fontbox</artifactId>
</dependency>
<dependency>
    <groupId>commons-logging</groupId>
    <artifactId>commons-logging</artifactId>
</dependency>
```
### Optimized Font Substitution 
To improve rendering quality for documents which do not include embedded fonts it is suggest that the Ghostscripts fonts are installed to better support the standard 14 Adobe fonts. 

Ghostscript, which are freely available at:
[https://sourceforge.net/projects/gs-fonts/files/gs-fonts/](https://sourceforge.net/projects/gs-fonts/files/gs-fonts/)

Font installation procedure vary by platform.  But once installed, the viewers font cache can cleared and re-scanned using the preference dialog. 

### Content Stream Font Embedding
When an annotation's content stream contains renderable text the library will embedded a subset of the specified font in the file.  This support can be improved by making sure the icepdf-fonts.jar is also on the class path. If your usage case does not include writing annotations or signatures with visible annotations this jars is not needed on the classpath
```xml
<dependency>
    <groupId>com.github.pcorless.icepdf</groupId>
    <artifactId>icepdf-fonts</artifactId>
    <version>${version}</version>
</dependency>
```

### Reading Fonts from the classpath
It may be desirable to bundles fonts with your application to aid in rendering fonts.  This can be achieved with the following code:

```
// get an instance to the singleton FontManager
FontManager fontManager = FontManager.getInstance();
// read four fonts from the package fonts
fontManager.readFontPackage("fonts", Arrays.asList(
                new String[]{"CenturySchL-Bold.pfb",
                        "Dingbats.pfb",
                        "NimbusMonL-Bold.pfb",
                        "NimbusSanL-Bold.pfb"}));
```

### CCITT Fax Images
Nothing to add: since 8.0, icepdf decodes CCITT fax images itself. TwelveMonkeys ImageIO is no longer a dependency.

### JBIG2 Images
```xml
<dependency>
    <groupId>org.apache.pdfbox</groupId>
    <artifactId>jbig2-imageio</artifactId>
</dependency>
```
### JPEG 2000 Images
Since 8.0 JPEG 2000 images are decoded by jpx-imageio, a core dependency, so there's nothing to add. If you added
`com.github.jai-imageio:jai-imageio-jpeg2000` for an earlier version, you can drop it.
```xml
<dependency>
    <groupId>com.github.pcorless</groupId>
    <artifactId>jpx-imageio</artifactId>
</dependency>
```

## Embedded Font Support
icepdf 7.0.0 and onward uses the Apache FontBox library and can read all embedded fonts in the PDF specification. Font rendering in icepdf 7.0.0 is officially 100% open source and licensed under Apache 2.0. Earlier version of the library depended on a proprietary library that is no longer supported.  

## Rendering Options
The rendering core by default will preserve image quality and draw images as they were intended by the original author. The only exception to this rule will occur if the JVM does not have enough memory to load an image, at which time the rendering core will try to compensate by scaling the image to a smaller size in an attempt to display the image using a smaller memory foot print.

The imaging core can be configured to scale images. Image scaling in some cases can reduce the amount of memory used by the rendering core but can also results in a lose of image quality. The following table describes the three different types of images scaling available in the imaging core.

## Summary of Image Scaling Configuration Properties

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

## System Properties

Many system properties are available for configuring icepdf. They can be set programmatically or
on the command line. The properties added or changed in 8.0 (threading, memory budgets, mapped files,
reduced image decode, reading order and more) are on their own page:
[System properties added or changed in 8.0](./System-Properties-in-8).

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

### Encryption

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.security.jceProvider` | `org.bouncycastle.jce.provider.BouncyCastleProvider` | JCE security provider class used for decryption. |

### Imaging

The image *reference type* and its scaling knobs are documented in
[Summary of Image Scaling Configuration Properties](#summary-of-image-scaling-configuration-properties)
above. Additional imaging flags:

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.imageProxy` | `true` | Decode images on a background thread. Set `false` to decode inline. |
| `org.icepdf.core.imageReference.eagerDecode` | `false` | Pre-decode page images ahead of the content parser. |
| `org.icepdf.core.imagedecoder.imageio.caching.enabled` | `false` | Enables ImageIO disk caching during decode. |
| `org.icepdf.core.imageDrawCmd.scale.enabled` | `false` | Enables draw-time downscaling of oversized images. |
| `org.icepdf.core.ccittfax.checkParentBlackIs1` | `false` | Honour a parent resource's `BlackIs1` when a CCITT fax stream omits it. |

### Threading

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.library.threadPoolSize` | *(derived: CPUs − 1)* | General decode/parse thread pool size. An explicit value is floored at 1. |
| `org.icepdf.core.library.imageThreadPoolSize` | *(derived: CPUs − 1)* | Dedicated image-decode thread pool size. |
| `org.icepdf.core.library.threadPoolCap` | `8` | Upper cap applied to the derived pool sizes above. |

### Caching

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.streamcache.enabled` | `true` | Caches decompressed stream bytes. Set `false` to disable. (Formerly `filecache.enabled`.) |
| `org.icepdf.core.views.imagePoolEnabled` | `true` | Enables the decoded-image pool shared across views. |

### Rendering quality — screen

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

### Rendering quality — print

Same hint set as *screen*, applied to printing: `org.icepdf.core.print.alphaInterpolation`,
`.antiAliasing`, `.textAntiAliasing`, `.colorRender`, `.dither`, `.fractionalmetrics`,
`.interpolation`, `.render`, `.stroke`, `.background`. Tiling patterns additionally honour
`org.icepdf.core.tiling.antiAliasing` and `org.icepdf.core.tiling.interpolation`.

### Rendering behaviour

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.paint.disableAlpha` | `false` | Disables alpha compositing. |
| `org.icepdf.core.paint.disableClipping` | `false` | Disables clip-path application. |
| `org.icepdf.core.paint.disableBlendComposite` | `false` | Disables custom blend-mode compositing. |
| `org.icepdf.core.disableTransparencyGroup` | `false` | Disables transparency-group rasterization. |
| `org.icepdf.core.disableXObjectSMask` | `false` | Disables soft-mask handling on form XObjects. |
| `org.icepdf.core.enabledOverPrint` | `true` | Honours overprint (OP/op) in the content stream. |
| `org.icepdf.core.overpaint` | `false` | Legacy overprint approximation in the graphics state. |
| `org.icepdf.core.cmyk.subtractive` | `true` | Uses subtractive CMYK blending. |
| `org.icepdf.core.cmyk.disableICCProfile` | `false` | Skips the ICC profile for CMYK conversion (naive path). |
| `org.icepdf.core.enabledFontFallback` | `false` | Substitutes a fallback font when a glyph is missing. |
| `org.icepdf.core.text.optimized` | `true` | Enables optimized text-shape handling. |
| `org.icepdf.core.strokeAdjustmentEnabled` | *(unset)* | Enables stroke-width adjustment during path painting. |
| `org.icepdf.core.views.page.progressivePaint` | `true` | Paints pages progressively as content decodes. |

### Text extraction & reading order

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.views.page.text.readingOrder` | *(unset)* | Text ordering strategy: `plot` (content-stream order), `ysort` (top-to-bottom), `xycut` (geometry-driven columns). Supersedes `preserveColumns` when set. Unknown values log a warning and fall back to `plot`. |
| `org.icepdf.core.views.page.text.preserveColumns` | `true` | When `readingOrder` is unset, `true` keeps content-stream plot order; `false` applies a global y-sort. |
| `org.icepdf.core.views.page.text.trim.duplicates` | `false` | Removes duplicated (overprinted) glyphs from extracted text. |

### Annotations

| Property | Default | Description |
|----------|--------:|-------------|
| `org.icepdf.core.annotations.interactive.enabled` | `true` | Enables interactive annotation handling in the viewer. |
| `org.icepdf.core.page.annotation.privateProperty.enabled` | `false` | Exposes private annotation properties. |
| `org.icepdf.core.views.page.annotation.highlightContent.enabled` | `true` | Draws highlight-annotation content overlays. |

Annotation *appearance* colors/sizes (highlight, strike-out, ink, line, square/circle, free-text,
outline, etc.) are also configurable — these were carried over from the previous wiki revision and
their key names are unchanged; consult the source for current defaults if precise values matter.

### Deprecated / removed

| Flag | Status |
|------|--------|
| `org.icepdf.core.target.*` | **Renamed** to `org.icepdf.core.screen.*` / `org.icepdf.core.print.*`. |
| `org.icepdf.core.library.painterThreadPoolSize` | **Removed.** No painter pool exists. |
| `org.icepdf.core.ccittfax.jai` | **Removed.** The JAI CCITT path is gone. |
| `org.icepdf.core.awtFontLoading` | **Removed.** No longer read. |
| `org.icepdf.core.views.imagePoolSize` | **Ignored.** No longer read; use `imagePoolEnabled` instead. |
| `org.icepdf.core.filecache.enabled` | **Renamed** to `org.icepdf.core.streamcache.enabled`. The old name is a no-op. |

