# API Reference

Complete listing of all public types in OpenFontSharp.

---

## Core Classes

### OpenFontReader

| Member | Description |
|--------|-------------|
| `Read(Stream, int, ReadFlags)` | Read font from stream, returns `Typeface` |
| `ReadPreview(Stream)` | Fast metadata preview, returns `PreviewFontInfo` |
| `IsTtcf(ushort, ushort)` | Detect TrueType Collection format |
| `IsWoff(ushort, ushort)` | Detect WOFF 1.0 format |
| `IsWoff2(ushort, ushort)` | Detect WOFF 2.0 format |

### Typeface

See [Typeface API](Typeface-API) for full reference.

**Key properties:** `Name`, `FontSubFamily`, `PostScriptName`, `UnitsPerEm`, `GlyphCount`, `Ascender`, `Descender`, `Bounds`, `HasTtfOutline`, `IsCffFont`

**Key methods:** `GetGlyphIndex()`, `GetGlyph()`, `GetGlyphName()`, `GetAdvanceWidthFromGlyphIndex()`, `GetKernDistance()`, `GetAllKerningPairs()`, `CollectUnicode()`, `CalculateScaleToPixel()`

### PreviewFontInfo

| Member | Description |
|--------|-------------|
| `Name` | Font family name |
| `SubFamilyName` | Style (Regular, Bold, etc.) |
| `PostScriptName` | PostScript identifier |
| `WeightClass` | CSS weight value (400=Regular, 700=Bold) |
| `WidthClass` | Width class value |
| `OS2FsSelection` | Style flags (Bold, Italic, etc.) |
| `IsFontCollection` | True if TTC file |
| `MemberCount` | Number of fonts in TTC |
| `GetMember(int)` | Get TTC member info |
| `IsWebFont` | True if WOFF/WOFF2 |

---

## Subsetting (OpenFontSharp.Subsetting)

### FontSubsetter (static)

| Member | Description |
|--------|-------------|
| `Subset(byte[], ISet<ushort>)` | Subset from raw bytes |
| `Subset(Typeface, ISet<ushort>)` | Subset from parsed Typeface |
| `GenerateSubsetPrefix()` | Random 6-char prefix for PDF naming |

### SubsetResult (record)

| Member | Type | Description |
|--------|------|-------------|
| `FontData` | `byte[]` | Subsetted TTF binary |
| `GlyphIdMap` | `Dictionary<ushort, ushort>` | Old -> new glyph ID mapping |
| `RetainedGlyphCount` | `int` | Glyphs in subset |
| `OriginalGlyphCount` | `int` | Glyphs in original font |
| `SubsetPrefix` | `string` | 6-char prefix |

### GlyphCollector (static)

| Member | Description |
|--------|-------------|
| `Collect(Typeface, ISet<ushort>)` | Collect glyph IDs including composite dependencies |

### TtfWriter

| Member | Description |
|--------|-------------|
| `AddTable(string, byte[])` | Add a table (4-char tag) |
| `Build()` | Build complete TTF binary |

---

## Shaping (OpenFontSharp.Shaping)

### BasicLatinShaper (static)

| Member | Description |
|--------|-------------|
| `Shape(Typeface, string)` | Shape text, returns `ShapingResult` |

### ScriptDetector (static)

| Member | Description |
|--------|-------------|
| `RequiresComplexShaping(string)` | Check if text needs complex shaper |
| `RequiresComplexShaping(ReadOnlySpan<char>)` | Span overload |

### ShapingResult (record)

| Member | Type | Description |
|--------|------|-------------|
| `GlyphIds` | `ushort[]` | Shaped glyph IDs |
| `Advances` | `int[]` | Advance widths (font units) |
| `RequiresComplexShaping` | `bool` | True if complex scripts detected |

---

## Metrics (OpenFontSharp.Metrics)

### FontLoader (static)

| Member | Description |
|--------|-------------|
| `LoadFromFile(string)` | Load font info from file path |
| `LoadFromBytes(byte[])` | Load font info from bytes |
| `FromTypeface(Typeface, byte[])` | Extract info from parsed Typeface |

### FontInfo (record)

| Member | Type | Description |
|--------|------|-------------|
| `FamilyName` | `string` | Font family name |
| `SubFamily` | `string` | Style name |
| `Ascent` | `int` | Ascender (font units) |
| `Descent` | `int` | Descender (font units) |
| `CapHeight` | `int` | Capital letter height |
| `XHeight` | `int` | Lowercase x height |
| `UnitsPerEm` | `int` | Design units per em |
| `GlyphWidths` | `ushort[]` | Per-glyph advance widths |
| `GlyphCount` | `int` | Total glyphs |
| `FontData` | `byte[]` | Raw font binary |

### TextMeasurer (static)

| Member | Description |
|--------|-------------|
| `MeasureWidth(Typeface, string, double)` | Measure text width at font size |
| `MeasureWidth(FontInfo, string, double)` | Measure using FontInfo |

### ToUnicodeCMapBuilder (static)

| Member | Description |
|--------|-------------|
| `Build(IDictionary<int, int>)` | Generate PDF CMap from glyph-to-Unicode mapping |

---

## Core Types

### Glyph

| Member | Type | Description |
|--------|------|-------------|
| `GlyphIndex` | `ushort` | Index in font |
| `Bounds` | `Bounds` | Bounding box |
| `OriginalAdvanceWidth` | `ushort` | Advance width |
| `EndPoints` | `ushort[]` | Contour end indices |
| `GlyphPoints` | `GlyphPointF[]` | Outline points |
| `GlyphInstructions` | `byte[]` | TrueType hinting bytecode |
| `GlyphClass` | `GlyphClassKind` | Base, Ligature, Mark, Component |

### Bounds (readonly struct)

| Member | Type | Description |
|--------|------|-------------|
| `XMin` | `short` | Left edge |
| `YMin` | `short` | Bottom edge |
| `XMax` | `short` | Right edge |
| `YMax` | `short` | Top edge |

### KerningPair (readonly record struct)

| Member | Type | Description |
|--------|------|-------------|
| `LeftGlyphId` | `ushort` | Left glyph |
| `RightGlyphId` | `ushort` | Right glyph |
| `Value` | `short` | Adjustment (font units) |
| `Source` | `KerningSource` | KernTable or GPOS |

---

## Enums

### ReadFlags

| Value | Description |
|-------|-------------|
| `Full` | Load all tables (default) |
| `Name` | Name table only |
| `Metrics` | Metrics tables only |
| `AdvancedLayout` | GSUB/GPOS/GDEF |
| `Variation` | Variation tables |

### TranslatedOS2FontStyle (Flags)

| Value | Description |
|-------|-------------|
| `UNSET` | No style |
| `ITALIC` | Italic |
| `BOLD` | Bold |
| `REGULAR` | Regular |
| `OBLIQUE` | Oblique |

### KerningSource

| Value | Description |
|-------|-------------|
| `KernTable` | Legacy kern table |
| `GPOS` | OpenType GPOS |

### LineSpacingChoice

| Value | Description |
|-------|-------------|
| `TypoMetric` | OS/2 typo metrics |
| `Windows` | Windows metrics |
| `Mac` | Mac metrics |

### TrimMode

| Value | Description |
|-------|-------------|
| `No` | Full data |
| `EssentailLayoutInfo` | Layout only |
| `Restored` | Restored from trim |

### OS2WidthClass

| Value | Description |
|-------|-------------|
| `UltraCondensed` (1) | Ultra condensed |
| `ExtraCondensed` (2) | Extra condensed |
| `Condensed` (3) | Condensed |
| `SemiCondensed` (4) | Semi condensed |
| `Normal`/`Medium` (5) | Normal width |
| `SemiExpanded` (6) | Semi expanded |
| `Expanded` (7) | Expanded |
| `ExtraExpanded` (8) | Extra expanded |
| `UltraExpanded` (9) | Ultra expanded |

---

## See Also

- [Typeface API](Typeface-API) -- Detailed Typeface usage
- [Getting Started](Getting-Started) -- Quick start guide
