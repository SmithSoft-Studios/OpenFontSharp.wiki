# Kerning

OpenFontSharp parses legacy kern and OpenType GPOS data. The convenience kerning APIs (`GetKernDistance`, `GetAllKerningPairs`) use **only the legacy kern table**; GPOS kerning is available through the basic shaper when you opt in.

```csharp
ushort left = font.GetGlyphIndex('A');
ushort right = font.GetGlyphIndex('V');
short adjustment = font.GetKernDistance(left, right);
Console.WriteLine($"AV adjustment: {adjustment} design units");

foreach (var pair in font.GetAllKerningPairs())
{
    string leftName = font.GetGlyphName(pair.LeftGlyphId) ?? pair.LeftGlyphId.ToString();
    string rightName = font.GetGlyphName(pair.RightGlyphId) ?? pair.RightGlyphId.ToString();
    Console.WriteLine($"{leftName} + {rightName}: {pair.Value} ({pair.Source})");
}
```

`GetKernDistance` returns zero when no kern table exists. `GetAllKerningPairs` returns an empty list in that case; it does **not** enumerate GPOS pairs.

`KerningPair` is a readonly record struct with `LeftGlyphId`, `RightGlyphId`, `Value`, and `Source`. `KerningSource` includes `KernTable` and `GPOS`, but that enum does not imply the convenience enumerator produces both sources.

## Basic shaping

`BasicLatinShaper` adds nonzero legacy pair adjustments to horizontal advances for text not flagged as complex. By default it does not apply GPOS; see below. Avoid applying legacy kerning twice if you already use its advances.

Values and availability depend on the font. A font may have GPOS kerning without any legacy kern data; a zero legacy adjustment does not prove there is no typographic adjustment.

## GPOS integration

`BasicLatinShaper.Shape(typeface, text, new ShapingOptions { EnableGposPositioning = true })` opts in to GPOS PairPos formats 1 and 2 (the `kern` feature) and MarkBasePos (`mark`) Latin mark placement; per-glyph offsets are returned in `ShapingResult.XOffsets` and `YOffsets`. The default overload is unchanged. When a supported GPOS `kern` lookup is present it takes precedence over the legacy `kern` table, so advances are not kerned twice.

`font.GPOSTable` is optional parsed layout data. Advanced clients can integrate it with their own positioning engine, selecting scripts, languages, features, and lookups appropriately. OpenFontSharp does not offer a convenience API that flattens all GPOS effects into a complete pair list.

For complete shaping and mark placement, use an appropriate full shaping engine. See [Text Shaping](Text-Shaping), [Typeface API](Typeface-API), and [Compatibility](Compatibility).
