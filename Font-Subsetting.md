# Font Subsetting

Font subsetting strips unused glyphs from a font file, producing a smaller TTF binary containing only the characters actually used. This is essential for PDF embedding where full fonts (100-500 KB) would bloat file sizes.

---

## Overview

A typical font contains 500-3,000+ glyphs, but a document may only use 30-100 unique characters. Subsetting reduces embedded font size by 30-60% or more.

**Example:**
- Roboto Regular: 168 KB (1,294 glyphs)
- Subset for "Hello World": ~5 KB (8 unique glyphs)
- **97% size reduction**

---

## Quick Start

```csharp
using OpenFontSharp.Subsetting;

byte[] fontData = File.ReadAllBytes("Roboto-Regular.ttf");
var usedGlyphs = new HashSet<ushort> { 0, 43, 72, 79, 82 };

SubsetResult result = FontSubsetter.Subset(fontData, usedGlyphs);

Console.WriteLine($"Original: {fontData.Length:N0} bytes");
Console.WriteLine($"Subset: {result.FontData.Length:N0} bytes");
Console.WriteLine($"Glyphs: {result.OriginalGlyphCount} -> {result.RetainedGlyphCount}");
```

---

## FontSubsetter API

```csharp
public static class FontSubsetter
{
    // Subset from raw font bytes
    public static SubsetResult Subset(byte[] fontData, ISet<ushort> usedGlyphIds);

    // Subset from parsed Typeface
    public static SubsetResult Subset(Typeface typeface, ISet<ushort> usedGlyphIds);

    // Generate 6-character random prefix for PDF naming (e.g., "ABCDEF")
    public static string GenerateSubsetPrefix();
}
```

### SubsetResult

```csharp
public record SubsetResult(
    byte[] FontData,                         // Subsetted TTF binary
    Dictionary<ushort, ushort> GlyphIdMap,   // Old glyph ID -> new contiguous ID
    int RetainedGlyphCount,                  // Glyphs in subset (including .notdef)
    int OriginalGlyphCount,                  // Glyphs in original font
    string SubsetPrefix);                    // 6-char prefix for PDF naming
```

---

## Collecting Used Glyphs

Before subsetting, you need to know which glyphs are used. Map your text characters to glyph IDs:

```csharp
var reader = new OpenFontReader();
using var stream = new MemoryStream(fontData);
var typeface = reader.Read(stream);

// Collect glyphs for your document text
var usedGlyphs = new HashSet<ushort> { 0 }; // Always include .notdef (glyph 0)

string documentText = "Hello World! This is my PDF content.";
foreach (char c in documentText)
{
    ushort gid = typeface.GetGlyphIndex(c);
    if (gid > 0)
        usedGlyphs.Add(gid);
}

var result = FontSubsetter.Subset(fontData, usedGlyphs);
```

---

## Glyph ID Remapping

The subsetter remaps glyph IDs to be contiguous (0, 1, 2, 3...) since gaps would waste space in the output tables. The `GlyphIdMap` provides the old-to-new mapping:

```csharp
var result = FontSubsetter.Subset(fontData, usedGlyphs);

foreach (var (oldId, newId) in result.GlyphIdMap)
{
    Console.WriteLine($"  Glyph {oldId} -> {newId}");
}
// Output:
//   Glyph 0 -> 0      (.notdef stays at 0)
//   Glyph 43 -> 1
//   Glyph 72 -> 2
//   Glyph 79 -> 3
//   Glyph 82 -> 4
```

Use this map to update glyph references in your PDF content streams and CMap entries.

---

## GlyphCollector

The `GlyphCollector` resolves composite glyph dependencies. Composite glyphs (like accented characters) reference other glyphs as components. The collector ensures all dependencies are included:

```csharp
using OpenFontSharp.Subsetting;

// Automatically includes composite glyph dependencies
IReadOnlyList<ushort> allNeeded = GlyphCollector.Collect(typeface, usedGlyphs);
// May include more glyphs than usedGlyphs if composites reference other glyphs
```

**Note:** `FontSubsetter.Subset()` calls `GlyphCollector` internally -- you don't need to call it separately.

---

## TtfWriter (Low-Level)

For advanced use cases, `TtfWriter` builds a TTF binary from individual tables:

```csharp
using OpenFontSharp.Subsetting;

var writer = new TtfWriter();
writer.AddTable("head", headBytes);   // Each tag must be 4 chars
writer.AddTable("hhea", hheaBytes);
writer.AddTable("maxp", maxpBytes);
writer.AddTable("cmap", cmapBytes);
writer.AddTable("glyf", glyfBytes);
writer.AddTable("loca", locaBytes);
writer.AddTable("hmtx", hmtxBytes);

byte[] ttfBinary = writer.Build();
// Produces a valid TTF with sorted tables, checksums, and padding
```

---

## Tables Rebuilt During Subsetting

The subsetter rebuilds these TTF tables with only the retained glyphs:

| Table | Description |
|-------|-------------|
| `head` | Updated checksum adjustment |
| `hhea` | Updated numberOfHMetrics |
| `maxp` | Updated numGlyphs |
| `OS/2` | Copied from original |
| `name` | Copied from original |
| `cmap` | Rebuilt with remapped glyph IDs |
| `glyf` | Only retained glyph outlines |
| `loca` | Rebuilt glyph offset table |
| `hmtx` | Only retained glyph metrics |
| `post` | Minimal format 3.0 (no names) |

---

## PDF Integration

For PDF embedding, use the subset prefix in the font name:

```csharp
var result = FontSubsetter.Subset(fontData, usedGlyphs);

// PDF convention: "ABCDEF+FontName"
string pdfFontName = $"{result.SubsetPrefix}+Roboto-Regular";

// Embed result.FontData as the FontFile2 stream
// Use result.GlyphIdMap to remap glyph IDs in content streams
```

---

## Limitations

- **TTF only** -- CFF/OTF fonts are returned unchanged (full embedding)
- **No OpenType feature preservation** -- GSUB/GPOS tables are not included in the subset
- **Composite glyphs** -- Automatically resolved via GlyphCollector

---

## See Also

- [Getting Started](Getting-Started) -- Installation and quick start
- [Typeface API](Typeface-API) -- Glyph lookup and metrics
- [Font Metrics](Font-Metrics) -- ToUnicode CMap generation
