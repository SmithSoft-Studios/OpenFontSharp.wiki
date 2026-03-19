# Text Shaping

Text shaping converts Unicode text into positioned glyphs. OpenFontSharp provides a pure C# `BasicLatinShaper` for Latin, Cyrillic, and Greek scripts, plus a `ScriptDetector` to determine when complex shaping (HarfBuzzSharp) is needed.

---

## Overview

Text shaping performs three steps:

1. **Cmap lookup** -- Map Unicode codepoints to glyph IDs
2. **GSUB substitution** -- Apply ligatures (fi, fl, ffi, etc.)
3. **Kerning** -- Adjust spacing between glyph pairs

For simple scripts (Latin, Cyrillic, Greek), `BasicLatinShaper` handles all three steps in pure C#. For complex scripts (Arabic, Hebrew, CJK, Indic), an external shaper like HarfBuzzSharp is required.

---

## BasicLatinShaper

```csharp
using OpenFontSharp.Shaping;

var reader = new OpenFontReader();
using var stream = File.OpenRead("Roboto-Regular.ttf");
var typeface = reader.Read(stream);

ShapingResult result = BasicLatinShaper.Shape(typeface, "Office");

Console.WriteLine($"Glyph IDs: {string.Join(", ", result.GlyphIds)}");
Console.WriteLine($"Advances: {string.Join(", ", result.Advances)}");
Console.WriteLine($"Needs complex: {result.RequiresComplexShaping}");
```

### ShapingResult

```csharp
public record ShapingResult(
    ushort[] GlyphIds,             // Glyph IDs after shaping
    int[] Advances,                // Advance width per glyph (font units)
    bool RequiresComplexShaping);  // True if text needs HarfBuzzSharp
```

### What BasicLatinShaper Does

| Step | Feature | Details |
|------|---------|---------|
| 1 | Cmap lookup | Maps each Unicode character to its glyph ID |
| 2 | GSUB ligatures | Applies GSUB format 4 lookup tables (e.g., f+i -> fi ligature) |
| 3 | Kern table | Reads legacy kern table pair adjustments |
| 3 | GPOS format 1 | Reads OpenType pair positioning adjustments |

### Ligature Example

```
Input:  "Office"
Step 1: O, f, f, i, c, e          (6 glyphs via cmap)
Step 2: O, ffi-ligature, c, e     (4 glyphs after GSUB)
Step 3: Apply kerning adjustments  (adjust advances)
Output: [50, 161, 70, 72]         (4 glyph IDs)
        [1297, 1600, 1100, 1100]  (4 advances)
```

---

## Script Detection

Use `ScriptDetector` to determine whether text requires complex shaping:

```csharp
using OpenFontSharp.Shaping;

// Simple scripts (BasicLatinShaper handles these)
ScriptDetector.RequiresComplexShaping("Hello World");  // false
ScriptDetector.RequiresComplexShaping("Bonjour");      // false
ScriptDetector.RequiresComplexShaping("Привет");        // false (Cyrillic)
ScriptDetector.RequiresComplexShaping("Ελληνικά");      // false (Greek)

// Complex scripts (need HarfBuzzSharp)
ScriptDetector.RequiresComplexShaping("مرحبا");         // true (Arabic)
ScriptDetector.RequiresComplexShaping("שלום");           // true (Hebrew)
ScriptDetector.RequiresComplexShaping("こんにちは");      // true (Japanese)
ScriptDetector.RequiresComplexShaping("你好");            // true (Chinese)
ScriptDetector.RequiresComplexShaping("안녕하세요");       // true (Korean)
ScriptDetector.RequiresComplexShaping("नमस्ते");         // true (Devanagari)
```

### Supported Script Ranges

**Simple (BasicLatinShaper):**
- Basic Latin (U+0000-007F)
- Latin Extended (U+0080-024F)
- Latin Extended Additional (U+1E00-1EFF)
- Cyrillic (U+0400-04FF)
- Greek (U+0370-03FF)
- Common symbols and punctuation

**Complex (requires external shaper):**
- Arabic (U+0600-06FF)
- Hebrew (U+0590-05FF)
- Devanagari (U+0900-097F)
- Bengali (U+0980-09FF)
- Tamil (U+0B80-0BFF)
- Thai (U+0E00-0E7F)
- Lao (U+0E80-0EFF)
- Tibetan (U+0F00-0FFF)
- Myanmar (U+1000-109F)
- Khmer (U+1780-17FF)
- CJK Unified Ideographs (U+4E00-9FFF)
- CJK Extension A (U+3400-4DBF)
- Hiragana (U+3040-309F)
- Katakana (U+30A0-30FF)
- Hangul Syllables (U+AC00-D7AF)

### Span Overload

For performance-critical code, use the `ReadOnlySpan<char>` overload:

```csharp
ReadOnlySpan<char> text = "Hello".AsSpan();
bool needsComplex = ScriptDetector.RequiresComplexShaping(text);
```

---

## Mixed Script Handling

If text contains any complex script characters, `RequiresComplexShaping` returns `true`. The `BasicLatinShaper` still produces glyph IDs for all characters (via cmap lookup), but sets `RequiresComplexShaping = true` on the result:

```csharp
// Mixed Latin + Arabic
var result = BasicLatinShaper.Shape(typeface, "Hello مرحبا");
// result.RequiresComplexShaping = true
// result.GlyphIds contains cmap lookups (but Arabic glyphs won't be correctly shaped)
```

**Recommendation:** Check `ScriptDetector.RequiresComplexShaping()` first and route to the appropriate shaper.

---

## Integration Pattern

```csharp
using OpenFontSharp.Shaping;

public ShapingResult ShapeText(Typeface typeface, string text)
{
    if (ScriptDetector.RequiresComplexShaping(text))
    {
        // Route to HarfBuzzSharp or other complex shaper
        return ShapeWithHarfBuzz(typeface, text);
    }

    // Use pure C# shaper for Latin/Cyrillic/Greek
    return BasicLatinShaper.Shape(typeface, text);
}
```

---

## See Also

- [Kerning](Kerning) -- Detailed kerning information
- [Typeface API](Typeface-API) -- Glyph lookup methods
- [Font Subsetting](Font-Subsetting) -- Using shaped glyph IDs for subsetting
