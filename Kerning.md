# Kerning

Kerning adjusts the spacing between specific pairs of glyphs for better visual appearance. OpenFontSharp supports both legacy `kern` table and modern GPOS pair positioning.

---

## Quick Start

```csharp
// Get kerning distance between two glyphs
ushort leftGlyph = typeface.GetGlyphIndex('A');
ushort rightGlyph = typeface.GetGlyphIndex('V');

short kernValue = typeface.GetKernDistance(leftGlyph, rightGlyph);
// Negative = tighter (e.g., -80), Positive = looser, Zero = no adjustment
Console.WriteLine($"AV kerning: {kernValue} font units");
```

---

## Kerning Sources

OpenFontSharp reads kerning data from two sources:

| Source | Table | Description |
|--------|-------|-------------|
| Legacy | `kern` | Traditional kerning table (format 0) |
| Modern | `GPOS` | OpenType pair positioning (format 1) |

The `GetKernDistance` method checks the kern table. For GPOS kerning, use `GetAllKerningPairs()` which returns pairs from both sources.

---

## Enumerating All Kerning Pairs

```csharp
IReadOnlyList<KerningPair> pairs = typeface.GetAllKerningPairs();

Console.WriteLine($"Total kerning pairs: {pairs.Count}");

foreach (var pair in pairs)
{
    string leftName = typeface.GetGlyphName(pair.LeftGlyphId);
    string rightName = typeface.GetGlyphName(pair.RightGlyphId);

    Console.WriteLine($"  {leftName} + {rightName} = {pair.Value} ({pair.Source})");
}
```

### KerningPair

```csharp
public readonly record struct KerningPair(
    ushort LeftGlyphId,     // Left glyph in pair
    ushort RightGlyphId,    // Right glyph in pair
    short Value,            // Adjustment in font units
    KerningSource Source);  // Where the pair was found

public enum KerningSource
{
    KernTable,  // Legacy kern table
    GPOS        // OpenType GPOS pair adjustment
}
```

---

## Applying Kerning to Text

```csharp
string text = "AVATAR";
var glyphIds = new List<ushort>();
foreach (char c in text)
    glyphIds.Add(typeface.GetGlyphIndex(c));

// Get base advances
var advances = new int[glyphIds.Count];
for (int i = 0; i < glyphIds.Count; i++)
    advances[i] = typeface.GetAdvanceWidthFromGlyphIndex(glyphIds[i]);

// Apply kerning
for (int i = 0; i < glyphIds.Count - 1; i++)
{
    short kern = typeface.GetKernDistance(glyphIds[i], glyphIds[i + 1]);
    advances[i] += kern;
}

// Now advances[] contains kerning-adjusted widths
```

**Note:** `BasicLatinShaper.Shape()` applies kerning automatically. Use manual kerning only when you need direct control.

---

## Common Kerning Pairs

Fonts typically define kerning for combinations like:

| Pair | Typical Value | Reason |
|------|--------------|--------|
| AV | -80 | V tucks under A's overhang |
| AW | -60 | Similar to AV |
| AT | -80 | T crossbar over A |
| To | -40 | o tucks under T |
| Yo | -50 | o tucks under Y |
| VA | -80 | Mirror of AV |
| WA | -60 | Mirror of AW |
| LT | -40 | T overhang near L |

---

## See Also

- [Typeface API](Typeface-API) -- GetKernDistance and glyph lookup
- [Text Shaping](Text-Shaping) -- Automatic kerning via BasicLatinShaper
