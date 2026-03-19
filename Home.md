# OpenFontSharp

**OpenFontSharp** is a lightweight, pure C# font reading library with zero external dependencies. It supports reading TrueType (TTF), OpenType (OTF), WOFF, WOFF2, and TrueType Collection (TTC) font files.

## Features

- **Font Reading** -- Parse all major font formats (TTF, OTF, WOFF, WOFF2, TTC)
- **Metadata Extraction** -- Font names, styles, metrics, supported scripts
- **Glyph Access** -- Unicode-to-glyph mapping, glyph outlines, bounding boxes
- **Text Shaping** -- Basic Latin shaping with GSUB ligatures and kerning (pure C#)
- **Font Subsetting** -- Strip unused glyphs for PDF embedding (30-60% size reduction)
- **Text Measurement** -- Calculate text width at any font size
- **Kerning** -- Kern table and GPOS pair adjustment support
- **Color Fonts** -- COLR/CPAL palette system
- **SVG Glyphs** -- SVG table support
- **Variable Fonts** -- FVAR/GVAR/STAT variation support
- **Math Layout** -- MATH table for mathematical typesetting
- **Memory Optimization** -- Trim/restore for layout-only scenarios
- **ToUnicode CMap** -- Generate PDF-compatible CMap streams

## Quick Start

```csharp
using OpenFontSharp;

var reader = new OpenFontReader();
using var stream = File.OpenRead("Roboto-Regular.ttf");
var typeface = reader.Read(stream);

Console.WriteLine($"Font: {typeface.Name}");
Console.WriteLine($"Style: {typeface.FontSubFamily}");
Console.WriteLine($"Glyphs: {typeface.GlyphCount}");
Console.WriteLine($"Units/Em: {typeface.UnitsPerEm}");
```

## Installation

OpenFontSharp is available as a Git submodule or can be referenced directly as a project:

```xml
<ProjectReference Include="lib/OpenFontSharp/src/OpenFontSharp/OpenFontSharp.csproj" />
```

## Requirements

- .NET 10 / C# 13
- Zero external dependencies

## Wiki Pages

- [Getting Started](Getting-Started) -- Installation and first steps
- [Reading Fonts](Reading-Fonts) -- Loading TTF, OTF, WOFF, TTC files
- [Typeface API](Typeface-API) -- Core Typeface class reference
- [Font Subsetting](Font-Subsetting) -- Subset fonts for PDF embedding
- [Text Shaping](Text-Shaping) -- Latin text shaping and script detection
- [Font Metrics](Font-Metrics) -- Text measurement and font info
- [Kerning](Kerning) -- Kerning pairs and GPOS positioning
- [Advanced Features](Advanced-Features) -- Color fonts, SVG, variable fonts, math
- [API Reference](API-Reference) -- Complete public API listing

## License

LGPL-3.0
