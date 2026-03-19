# Font Metrics

OpenFontSharp provides utilities for loading font information and measuring text without rendering.

---

## FontLoader

Quick font inspection that returns a `FontInfo` record with essential metrics:

```csharp
using OpenFontSharp.Metrics;

// From file path
FontInfo info = FontLoader.LoadFromFile("Roboto-Regular.ttf");

Console.WriteLine($"Family: {info.FamilyName}");       // "Roboto"
Console.WriteLine($"Style: {info.SubFamily}");          // "Regular"
Console.WriteLine($"Glyphs: {info.GlyphCount}");       // 1294
Console.WriteLine($"Units/Em: {info.UnitsPerEm}");     // 2048
Console.WriteLine($"Ascent: {info.Ascent}");            // 1900
Console.WriteLine($"Descent: {info.Descent}");          // -500
Console.WriteLine($"Cap Height: {info.CapHeight}");     // 1456
Console.WriteLine($"X-Height: {info.XHeight}");         // 1082

// From byte array
byte[] fontData = File.ReadAllBytes("font.ttf");
FontInfo info = FontLoader.LoadFromBytes(fontData);

// From an already-parsed Typeface
FontInfo info = FontLoader.FromTypeface(typeface, fontData);
```

### FontInfo Record

```csharp
public record FontInfo(
    string FamilyName,       // Font family name
    string SubFamily,        // Style name (Regular, Bold, etc.)
    int Ascent,              // Ascender in font units
    int Descent,             // Descender in font units (usually negative)
    int CapHeight,           // Capital letter height
    int XHeight,             // Lowercase 'x' height
    int UnitsPerEm,          // Design units per em (1000 or 2048)
    ushort[] GlyphWidths,    // Advance width per glyph ID
    int GlyphCount,          // Total number of glyphs
    byte[] FontData);        // Raw font binary
```

---

## TextMeasurer

Calculate the width of text at a given font size:

```csharp
using OpenFontSharp.Metrics;

// Measure using Typeface
double width = TextMeasurer.MeasureWidth(typeface, "Hello World", 12.0);
Console.WriteLine($"Width at 12pt: {width:F1} pt");

// Measure using FontInfo
FontInfo info = FontLoader.LoadFromFile("Roboto-Regular.ttf");
double width = TextMeasurer.MeasureWidth(info, "Hello World", 12.0);
```

### How Measurement Works

The measurer:
1. Maps each character to a glyph ID via the cmap table
2. Looks up the advance width for each glyph
3. Scales from font units to the target size: `width = sum(advances) * fontSize / unitsPerEm`

**Note:** `TextMeasurer` does not apply kerning or ligature substitution. For precise layout-aware measurement, shape the text first with `BasicLatinShaper`, then sum the adjusted advances.

### Layout-Aware Measurement

```csharp
using OpenFontSharp.Shaping;

// Shape first (applies ligatures and kerning)
var result = BasicLatinShaper.Shape(typeface, "Office");

// Sum shaped advances and scale
double totalAdvance = result.Advances.Sum();
double widthPt = totalAdvance * fontSize / typeface.UnitsPerEm;
```

---

## ToUnicodeCMapBuilder

Generates PDF `/ToUnicode` CMap streams. These are required in PDFs for text extraction (copy/paste) when using custom fonts with non-standard glyph ordering.

```csharp
using OpenFontSharp.Metrics;

// Map glyph IDs to Unicode codepoints
var glyphToUnicode = new Dictionary<int, int>
{
    { 0, 0x0000 },    // .notdef
    { 1, 0x0020 },    // space
    { 2, 0x0041 },    // A
    { 3, 0x0042 },    // B
    { 4, 0x0048 },    // H
    { 5, 0x0065 },    // e
    { 6, 0x006C },    // l
    { 7, 0x006F },    // o
};

byte[] cmapStream = ToUnicodeCMapBuilder.Build(glyphToUnicode);
// Returns ASCII-encoded PostScript CMap ready for PDF embedding
```

### CMap Output Format

The generated CMap follows the PDF specification format:

```
/CIDInit /ProcSet findresource begin
12 dict begin
begincmap
/CIDSystemInfo << /Registry (Adobe) /Ordering (UCS) /Supplement 0 >> def
/CMapName /Adobe-Identity-UCS def
/CMapType 2 def
1 begincodespacerange
<0000> <FFFF>
endcodespacerange
8 beginbfchar
<0000> <0000>
<0001> <0020>
<0002> <0041>
...
endbfchar
endcmap
```

---

## Combining Metrics Tools

A typical PDF embedding workflow:

```csharp
using OpenFontSharp;
using OpenFontSharp.Metrics;
using OpenFontSharp.Subsetting;

// 1. Load font
byte[] fontData = File.ReadAllBytes("Roboto-Regular.ttf");
FontInfo info = FontLoader.LoadFromBytes(fontData);

// 2. Collect used glyphs from document text
var reader = new OpenFontReader();
var typeface = reader.Read(new MemoryStream(fontData));

var usedGlyphs = new HashSet<ushort> { 0 };
var glyphToUnicode = new Dictionary<int, int> { { 0, 0 } };

foreach (char c in documentText)
{
    ushort gid = typeface.GetGlyphIndex(c);
    if (gid > 0)
    {
        usedGlyphs.Add(gid);
        glyphToUnicode[gid] = c;
    }
}

// 3. Subset the font
var subset = FontSubsetter.Subset(fontData, usedGlyphs);

// 4. Remap glyph-to-unicode for the subset
var remappedCmap = new Dictionary<int, int>();
foreach (var (oldGid, unicode) in glyphToUnicode)
{
    if (subset.GlyphIdMap.TryGetValue((ushort)oldGid, out ushort newGid))
        remappedCmap[newGid] = unicode;
}

// 5. Generate ToUnicode CMap
byte[] cmapStream = ToUnicodeCMapBuilder.Build(remappedCmap);

// 6. Embed subset.FontData and cmapStream into PDF
```

---

## See Also

- [Typeface API](Typeface-API) -- Per-glyph metrics and scaling
- [Text Shaping](Text-Shaping) -- Layout-aware text processing
- [Font Subsetting](Font-Subsetting) -- Glyph ID remapping
