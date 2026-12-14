# OpenFontSharp

OpenFontSharp is a lightweight, pure C# library for reading font metadata, character mappings, outlines, and OpenType tables. It targets .NET 10 and runs on Windows, Linux, and macOS without installed system fonts or native dependencies.

## Features and use cases

| Feature | Use case |
|---|---|
| Font and collection previews | Font pickers and metadata inventories |
| Character mapping, glyph outlines, and metrics | Coverage inspection and application-defined rendering |
| Basic GSUB substitution and legacy kern adjustments | Simple document text |
| TrueType and name-keyed CFF subsetting | Smaller glyph-addressed PDF font embedding |
| ToUnicode CMap helper | PDF extraction mappings, including sequences and supplementary code points |
| Color, SVG, bitmap, and MATH table access | Building format-specific rendering or layout integrations |
| Trim and restore | Keeping layout metrics while unloading outlines |

This is not a PDF writer, complete layout engine, or ready-made rasterizer. The basic shaper applies GPOS pair kerning and Latin mark placement only when you opt in. WOFF2 needs a host-supplied Brotli decoder and WOFF2 collections are not supported. Variable-font table parsing does not imply arbitrary-instance rendering. Layout and bitmap tables have explicit opt-in subset support for the formats documented in the compatibility guide. Subset size reduction depends on the font and requested glyphs; no percentage is guaranteed.

## Quick start

```shell
dotnet add package OpenFontSharp --version 1.5.1
```

```csharp
using OpenFontSharp;
using OpenFontSharp.Metrics;

using var stream = File.OpenRead("Roboto-Regular.ttf");
var font = new OpenFontReader().Read(stream)
    ?? throw new InvalidOperationException("The font could not be decoded.");
Console.WriteLine($"{font.Name ?? "(unnamed)"}: {font.GlyphCount} glyphs");
Console.WriteLine(TextMeasurer.MeasureWidth(font, "Hello", 12));
```

The reader closes its stream. The measurement above is in points when the size is in points, without shaping or kerning.

## Version 1.5.1

- Name-table records are decoded by platform and encoding, so family and style names prefer Windows US English, then English, then Mac English.
- `NameEntry.NameRecords` exposes each record's platform, encoding, language and name ID with its decoded value.
- Malformed name tables throw `InvalidDataException`.

## Version 1.5.0

- Selective table loading and source-retention controls.
- Opt-in Unicode cmap, layout, GDEF, COLR v0 and supported bitmap subsetting.
- WOFF1/WOFF2, CID CFF, CFF2, `seac`, and variable-TrueType improvements.
- Expanded hostile-input fuzz/smoke coverage and resource limits.

## Version 1.4.1

- TrueType simple-glyph records with zero contours are accepted as empty glyphs.
- Optional hinting instructions are preserved and truncated records are rejected.

## Version 1.4.0

- CFF2 (variable `.otf`) fonts can be read and subset to their default instance.
- CFF `seac` glyphs are subset together with their components.
- Variable TrueType instances at chosen axis values via a `FontSubsetter.Subset` overload.
- Opt-in Unicode `cmap` (formats 4 and 12) in subset output.
- COLR v1 fonts load; `Typeface.ColorTableVersion` reports the table version.
- Robustness and thread-safety audit: truncated or corrupt fonts fail with documented exceptions.
- Fixes: CID-keyed CFF `FDSelect` format 0, duplicate GPOS pair adjustments, fractional composite-glyph transforms.
- A per-feature [test coverage matrix](https://github.com/SmithSoft-Studios/OpenFontSharp/blob/main/docs/TEST-COVERAGE.md) with real fonts and independent references.

## Version 1.3.0

- WOFF2 conversion (`Woff2Converter.ToSfnt`) and WOFF2 subsetting, with a host Brotli hook.
- CID-keyed CFF subsetting.
- ToUnicode CMaps for sequences and supplementary code points.
- Opt-in GPOS pair and mark positioning in `BasicLatinShaper`.
- Read-only COLR v0 / CPAL access and fixed bitmap strike reading.
- Fix: the shaper no longer applies non-ligature GSUB lookups.

## Version 1.2.0

- Subsetting supports name-keyed CFF, WOFF1, and indexed collection members.
- Unsupported subset formats fail explicitly; output checksums and collection-member extraction are corrected.
- XML API documentation ships in the package.
- Accurate nullable reference metadata describes genuinely optional state. CLR signatures are preserved, but callers using nullable warnings-as-errors may need presence guards.

See [Compatibility](Compatibility), the [changelog](https://github.com/SmithSoft-Studios/OpenFontSharp/blob/main/CHANGELOG.md), and [tested README workflows](https://github.com/SmithSoft-Studios/OpenFontSharp/blob/main/README.md).

## Guides

- [Getting Started](Getting-Started)
- [Reading Fonts](Reading-Fonts)
- [Typeface API](Typeface-API)
- [Font Subsetting](Font-Subsetting)
- [Text Shaping](Text-Shaping)
- [Font Metrics](Font-Metrics)
- [Kerning](Kerning)
- [Advanced Features](Advanced-Features)
- [API Reference](API-Reference)
- [Compatibility](Compatibility)

## License

**MIT**, as declared in the repository [LICENSE.md](https://github.com/SmithSoft-Studios/OpenFontSharp/blob/main/LICENSE.md). The previous wiki label "LGPL-3.0" was incorrect.

Retain applicable upstream component notices listed in the [README](https://github.com/SmithSoft-Studios/OpenFontSharp/blob/main/README.md#license) and source headers. Font files have their own licenses and embedding permissions.
