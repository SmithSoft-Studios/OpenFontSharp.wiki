# Font Metrics

## Consolidated metrics

`FontLoader.LoadFromFile`, `LoadFromBytes`, and `FromTypeface` return `FontInfo` with family/style, ascent/descent, cap height, x-height, units per em, glyph count, glyph widths, and original bytes.

```csharp
using OpenFontSharp.Metrics;

FontInfo info = FontLoader.LoadFromFile("Roboto-Regular.ttf");
Console.WriteLine($"{info.FamilyName} {info.SubFamily}");
Console.WriteLine($"Units per em: {info.UnitsPerEm}");
Console.WriteLine($"Glyph count: {info.GlyphCount}");
```

`GlyphWidths` is indexed by **glyph ID**, not Unicode value. The loader currently reports `XHeight` as zero; it does not extract OS/2 x-height. Missing family/style records use the loader's existing `"Unknown"` / `"Regular"` fallbacks. Values depend on the actual font, not hard-coded example numbers.

## Measurement

```csharp
using OpenFontSharp;
using OpenFontSharp.Metrics;
using OpenFontSharp.Shaping;

var font = new OpenFontReader().Read(File.OpenRead("Roboto-Regular.ttf"))
    ?? throw new InvalidOperationException("The font could not be decoded.");
double unshapedPoints = TextMeasurer.MeasureWidth(font, "Hello", 12);
var shaped = BasicLatinShaper.Shape(font, "office");
if (shaped.RequiresComplexShaping)
    throw new NotSupportedException("Use a full shaping engine.");
double basicShapedPoints = shaped.Advances.Sum(a => (double)a) * 12 / font.UnitsPerEm;
```

The `Typeface` overload maps Unicode runes and sums hmtx advances without kerning/shaping. Font size and output use the same units. Missing characters map to glyph zero.

**Legacy overload warning:** `MeasureWidth(FontInfo, string, double)` directly indexes the width array by UTF-16 character value, with glyph-zero fallback for out-of-range indices. It does not perform cmap lookup. Do not use it as general-purpose text measurement for glyph-indexed widths returned by `FontLoader`.

Basic shaped measurement is only as complete as [BasicLatinShaper](Text-Shaping); it is not precise complex-script layout.

## ToUnicode and subset remapping

`ToUnicodeCMapBuilder.Build` emits an ASCII CMap with at most 100 entries per `beginbfchar`/`beginbfrange` block. Map a 16-bit PDF CID to a Unicode scalar or to a sequence of scalars (for example a ligature CID to "ffi"), including supplementary code points, which are written as UTF-16BE surrogate pairs without a BOM. Consecutive mappings may be emitted as `bfrange`. Lone surrogates and out-of-range IDs throw.

This example uses simple BMP text without shaping:

```csharp
using OpenFontSharp;
using OpenFontSharp.Metrics;
using OpenFontSharp.Subsetting;

byte[] bytes = File.ReadAllBytes("Roboto-Regular.ttf");
var font = new OpenFontReader().Read(new MemoryStream(bytes))
    ?? throw new InvalidOperationException("The font could not be decoded.");
const string text = "Hello";
var used = text.Select(c => font.GetGlyphIndex(c)).ToHashSet();
if (used.Contains(0))
    throw new InvalidOperationException("The font does not cover the text.");

var subset = FontSubsetter.Subset(bytes, used);
ushort Remap(ushort oldId) =>
    subset.GlyphIdMap.Count == 0 ? oldId : subset.GlyphIdMap[oldId];

var cidToUnicode = new Dictionary<int, int>();
foreach (char c in text)
    cidToUnicode.TryAdd(Remap(font.GetGlyphIndex(c)), c);

byte[] cmap = ToUnicodeCMapBuilder.Build(cidToUnicode);
File.WriteAllBytes("Hello-subset.ttf", subset.FontData);
File.WriteAllBytes("Hello-ToUnicode.txt", cmap);
```

An empty glyph map means IDs are unchanged: do not discard all extraction mappings in that case. Multiple characters may map to the same glyph; the application must choose the intended extraction mapping. A full PDF writer must emit matching CIDs/CID-to-GID mappings, widths, font dictionaries, and embedded streams. OpenFontSharp does not produce the PDF itself.

See [Font Subsetting](Font-Subsetting) and the [tested README examples](https://github.com/SmithSoft-Studios/OpenFontSharp/blob/main/README.md).
