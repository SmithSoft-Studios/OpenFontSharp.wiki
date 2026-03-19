# Advanced Features

OpenFontSharp supports advanced OpenType features including color fonts, SVG glyphs, variable fonts, mathematical typesetting, and bitmap fonts.

---

## Color Fonts (COLR/CPAL)

Color fonts use layered glyphs with color palettes. OpenFontSharp parses both the COLR (layer definitions) and CPAL (color palettes) tables.

```csharp
// Check for color font support
bool hasColor = typeface.HasColorTable();

// Access tables directly
COLR colr = typeface.COLRTable;
CPAL cpal = typeface.CPALTable;

if (colr != null && cpal != null)
{
    // Color font data is available for rendering
    Console.WriteLine("Color font detected");
}
```

---

## SVG Glyphs

Some fonts include SVG outlines for glyphs (commonly used for emoji):

```csharp
// Check for SVG table
bool hasSvg = typeface.HasSvgTable();

if (hasSvg)
{
    ushort glyphId = typeface.GetGlyphIndex(0x1F600); // Smiley emoji
    var sb = new StringBuilder();
    typeface.ReadSvgContent(glyphId, sb);

    string svgData = sb.ToString();
    // svgData contains the SVG XML for the glyph
}
```

---

## Variable Fonts

Variable fonts contain variation axes (weight, width, slant, etc.) that allow smooth interpolation between design extremes.

### Detecting Variable Fonts

```csharp
// Read with variation support
var typeface = reader.Read(stream, readFlags: ReadFlags.Full | ReadFlags.Variation);
```

### Variation Tables Parsed

| Table | Description |
|-------|-------------|
| `FVAR` | Font variation axes (weight, width, etc.) |
| `GVAR` | Glyph outline variations |
| `STAT` | Style attributes (axis labels) |
| `CVAR` | Control value table variations |
| `HVAR` | Horizontal metrics variations |
| `MVAR` | Global metrics variations |
| `AVAR` | Axis variation normalization |

---

## Mathematical Typesetting (MATH)

Fonts with MATH tables (e.g., STIX, Cambria Math) provide constants and glyph info for mathematical layout:

```csharp
// Check for math table
bool hasMath = typeface.HasMathTable();

if (hasMath)
{
    // Global math constants
    MathConstants consts = typeface.MathConsts;

    // Per-glyph math info
    ushort integralGlyph = typeface.GetGlyphIndex(0x222B); // Integral sign
    MathGlyphInfo mathInfo = typeface.GetMathGlyphInfo(integralGlyph);
}
```

---

## Bitmap Fonts (CBDT/CBLC)

Some fonts include embedded bitmap glyphs (common in emoji fonts):

```csharp
bool isBitmap = typeface.IsBitmapFont;

if (isBitmap)
{
    Glyph glyph = typeface.GetGlyph(glyphId);
    using var output = new MemoryStream();
    typeface.ReadBitmapContent(glyph, output);

    byte[] bitmapData = output.ToArray();
    // bitmapData contains the raw bitmap image
}
```

---

## Language and Script Support

Query which scripts and languages a font supports:

```csharp
Languages langs = typeface.Languages;
// Contains information about supported OpenType script/language tags
```

---

## OS/2 Table Details

Access detailed OS/2 metrics:

```csharp
OS2Table os2 = typeface.OS2Table;

// Style flags
OS2FsSelection sel = os2.fsSelection;
Console.WriteLine($"Bold: {sel.IsBold}");
Console.WriteLine($"Italic: {sel.IsItalic}");
Console.WriteLine($"Regular: {sel.IsRegular}");
Console.WriteLine($"Oblique: {sel.IsOblique}");
Console.WriteLine($"Use Typo Metrics: {sel.USE_TYPO_METRICS}");

// Translated style
TranslatedOS2FontStyle style = typeface.TranslateOS2FontStyle();
```

### Width Classes

```csharp
OS2WidthClass width = Typeface.TranslateOS2WidthClass(os2.usWidthClass);
// UltraCondensed, ExtraCondensed, Condensed, SemiCondensed,
// Normal/Medium, SemiExpanded, Expanded, ExtraExpanded, UltraExpanded
```

---

## Memory Optimization (Trim/Restore)

For applications that cache many fonts but only need layout metrics, trim typefaces to reduce memory:

```csharp
// Trim: discard glyph outlines and instructions
RestoreTicket ticket = typeface.TrimDown();

// Check trim state
bool isTrimmed = typeface.IsTrimmed();      // true
TrimMode mode = typeface.GetTrimMode();     // EssentailLayoutInfo

// Glyph lookup still works (returns metrics, not outlines)
ushort advance = typeface.GetAdvanceWidthFromGlyphIndex(glyphId); // Still works

// Restore when full glyph data is needed
using var stream = File.OpenRead("font.ttf");
typeface.RestoreUp(ticket, stream);

// Or with explicit reader
typeface.RestoreUp(ticket, new OpenFontReader(), stream);
```

### TrimMode

```csharp
public enum TrimMode
{
    No,                    // Full glyph data available
    EssentailLayoutInfo,   // Only layout metrics retained
    Restored               // Restored from trimmed state
}
```

---

## PostScript Glyph Names

Access the Adobe Glyph List for PostScript name lookups:

```csharp
// Get glyph name from glyph index
string name = typeface.GetGlyphName(glyphId); // e.g., "A", "fi", "space"

// Look up glyph by PostScript name
ushort glyphId = typeface.GetGlyphIndexByName("ampersand");
Glyph glyph = typeface.GetGlyphByName("ampersand");

// Enumerate all named glyphs
foreach (var map in typeface.GetGlyphNameIter())
{
    Console.WriteLine($"  [{map.GlyphIndex}] {map.GlyphName}");
}
```

---

## Grid-Fitting (gasp Table)

The `gasp` table provides grid-fitting and scan-conversion hints:

```csharp
Gasp gasp = typeface.GaspTable;
// Provides per-size hints for rasterization quality
```

---

## See Also

- [Typeface API](Typeface-API) -- Complete Typeface reference
- [Reading Fonts](Reading-Fonts) -- Parsed table list
- [Font Metrics](Font-Metrics) -- Measurement utilities
