# Getting Started

## Install

Use the .NET 10 SDK:

```shell
dotnet add package OpenFontSharp --version 1.4.0
```

The library has no external runtime package dependencies. You can alternatively use a project reference to a checkout. XML API documentation is included in the NuGet package.

## Read, inspect, and measure

```csharp
using OpenFontSharp;
using OpenFontSharp.Metrics;

byte[] bytes = File.ReadAllBytes("Roboto-Regular.ttf");
var font = new OpenFontReader().Read(new MemoryStream(bytes))
    ?? throw new InvalidOperationException("The font could not be decoded.");

ushort glyphId = font.GetGlyphIndex('A');
if (glyphId == 0)
    throw new InvalidOperationException("The font does not map A.");

Console.WriteLine(font.Name ?? "(unnamed)");
Console.WriteLine(font.GetAdvanceWidthFromGlyphIndex(glyphId));
Console.WriteLine(TextMeasurer.MeasureWidth(font, "Hello", 12));
FontInfo metrics = FontLoader.FromTypeface(font, bytes);
```

Advance widths and bounds are in font design units. Scale by `fontSize / UnitsPerEm`. Use the `Typeface` measurement overload for real fonts: the legacy `FontInfo` overload does not perform character-to-glyph mapping.

## Choose a workflow

- [Reading Fonts](Reading-Fonts): previews, collections, and WOFF decoding.
- [Typeface API](Typeface-API): mapping and optional outline access.
- [Text Shaping](Text-Shaping): basic substitutions, legacy kerning and opt-in GPOS; not complex shaping.
- [Font Subsetting](Font-Subsetting): map/shape against the original font, then subset and remap IDs.
- [Font Metrics](Font-Metrics): metrics and ToUnicode mappings.
- [Compatibility](Compatibility): nullable migration and format-specific preconditions.

Use TTF or supported CFF OTF for predictable outline workflows. WOFF1 reading needs a configured host zlib decoder; WOFF2 reading and subsetting need a host Brotli decoder. Collection members require an offset or member index depending on the API.

OpenFontSharp is MIT-licensed; font licenses and OS/2 embedding permissions must be respected separately.
