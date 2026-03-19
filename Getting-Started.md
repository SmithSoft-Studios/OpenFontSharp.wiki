# Getting Started

## Installation

OpenFontSharp is a pure C# library with zero external dependencies. Add it to your project as a project reference:

```xml
<ProjectReference Include="lib/OpenFontSharp/src/OpenFontSharp/OpenFontSharp.csproj" />
```

Or as a Git submodule:

```bash
git submodule add https://github.com/SmithSoft-Studios/OpenFontSharp.git lib/OpenFontSharp
```

## Requirements

- .NET 10 / C# 13
- No native binaries or NuGet packages required

## First Steps

### Reading a Font File

```csharp
using OpenFontSharp;

var reader = new OpenFontReader();
using var stream = File.OpenRead("Roboto-Regular.ttf");
var typeface = reader.Read(stream);

Console.WriteLine($"Font: {typeface.Name}");           // "Roboto"
Console.WriteLine($"Style: {typeface.FontSubFamily}"); // "Regular"
Console.WriteLine($"Glyphs: {typeface.GlyphCount}");   // 1294
Console.WriteLine($"Units/Em: {typeface.UnitsPerEm}"); // 2048
```

### Quick Font Preview (Metadata Only)

For fast inspection without full parsing:

```csharp
var reader = new OpenFontReader();
using var stream = File.OpenRead("Arial.ttf");
PreviewFontInfo preview = reader.ReadPreview(stream);

Console.WriteLine($"Name: {preview.Name}");
Console.WriteLine($"Style: {preview.SubFamilyName}");
Console.WriteLine($"Weight: {preview.WeightClass}");
Console.WriteLine($"Is Bold: {preview.OS2FsSelection.IsBold}");
```

### Looking Up a Glyph

```csharp
// Map Unicode codepoint to glyph ID
ushort glyphId = typeface.GetGlyphIndex('A'); // e.g., 36

// Get glyph data
Glyph glyph = typeface.GetGlyph(glyphId);
Console.WriteLine($"Advance width: {typeface.GetAdvanceWidthFromGlyphIndex(glyphId)}");
Console.WriteLine($"Bounds: ({glyph.MinX}, {glyph.MinY}) to ({glyph.MaxX}, {glyph.MaxY})");
```

### Measuring Text

```csharp
using OpenFontSharp.Metrics;

double widthPt = TextMeasurer.MeasureWidth(typeface, "Hello World", 12.0);
Console.WriteLine($"Text width at 12pt: {widthPt:F1} pt");
```

### Subsetting a Font

```csharp
using OpenFontSharp.Subsetting;

byte[] fontData = File.ReadAllBytes("Roboto-Regular.ttf");
var usedGlyphs = new HashSet<ushort> { 0, 36, 43, 75 }; // .notdef + specific glyphs

SubsetResult result = FontSubsetter.Subset(fontData, usedGlyphs);
Console.WriteLine($"Original: {fontData.Length:N0} bytes");
Console.WriteLine($"Subset: {result.FontData.Length:N0} bytes");
File.WriteAllBytes("subset.ttf", result.FontData);
```

### Text Shaping

```csharp
using OpenFontSharp.Shaping;

ShapingResult result = BasicLatinShaper.Shape(typeface, "Office");
Console.WriteLine($"Glyph IDs: {string.Join(", ", result.GlyphIds)}");
Console.WriteLine($"Advances: {string.Join(", ", result.Advances)}");
Console.WriteLine($"Needs complex shaping: {result.RequiresComplexShaping}");
```

## Supported Font Formats

| Format | Extension | Description |
|--------|-----------|-------------|
| TrueType | `.ttf` | Standard TrueType fonts |
| OpenType (TrueType) | `.otf` | OpenType with TrueType outlines |
| OpenType (CFF) | `.otf` | OpenType with PostScript outlines |
| WOFF | `.woff` | Web Open Font Format 1.0 |
| WOFF2 | `.woff2` | Web Open Font Format 2.0 |
| TrueType Collection | `.ttc` | Multiple fonts in one file |

## Next Steps

- [Reading Fonts](Reading-Fonts) -- Detailed font loading guide
- [Typeface API](Typeface-API) -- Full Typeface class reference
- [Font Subsetting](Font-Subsetting) -- PDF embedding optimization
- [Text Shaping](Text-Shaping) -- Glyph layout and ligatures
