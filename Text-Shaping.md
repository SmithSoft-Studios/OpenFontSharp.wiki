# Text Shaping

`BasicLatinShaper` provides basic mapping, available GSUB substitutions through a glyph-list adapter, legacy `kern` adjustments, and opt-in GPOS positioning. It is not a complete OpenType layout engine.

```csharp
using OpenFontSharp;
using OpenFontSharp.Shaping;

var font = new OpenFontReader().Read(File.OpenRead("Roboto-Regular.ttf"))
    ?? throw new InvalidOperationException("The font could not be decoded.");
var shaped = BasicLatinShaper.Shape(font, "office");
if (shaped.RequiresComplexShaping)
    throw new NotSupportedException("Use a full shaping engine for this text.");

double widthInPoints = shaped.Advances.Sum(a => (double)a) * 12 / font.UnitsPerEm;
Console.WriteLine(string.Join(", ", shaped.GlyphIds));
Console.WriteLine(widthInPoints);
```

## Actual behavior

- Maps each **UTF-16 character**, not each Unicode rune.
- Applies available GSUB lookups for unflagged text; it is not a configurable script/language/feature selection engine.
- Computes hmtx advances and applies legacy kern adjustments for unflagged text.
- Applies GPOS pair kerning (PairPos formats 1 and 2) and Latin mark-to-base placement only with `new ShapingOptions { EnableGposPositioning = true }`; the default does not. Offsets are in `ShapingResult.XOffsets` / `YOffsets`.
- Applies only `liga`/`clig` lookups for substitution, so ordinary letters are not replaced by unrelated alternates.
- For text flagged as complex, still emits character mappings and advances but skips basic substitutions/kerning; the output is not fully shaped text.
- Empty text produces empty glyph and advance arrays.

The result is a `ShapingResult` record: `ushort[] GlyphIds`, `int[] Advances` in font design units, and `bool RequiresComplexShaping`.

## Limits and integration

Use an external full shaping/layout engine for Arabic, Indic scripts, bidirectional text, combining-mark positioning, supplementary-plane text, or other complex typography. OpenFontSharp does not bundle or automatically call that engine.

`ScriptDetector.RequiresComplexShaping(string)` and its `ReadOnlySpan<char>` overload identify selected script ranges. A false result is **not** a guarantee that every character or layout requirement is supported.

Glyph substitutions depend on the font; do not rely on fixed IDs or guaranteed `ffi` substitution in an arbitrary font. The shaper supplies no source-cluster mapping. PDF extraction of ligatures requires application-provided Unicode sequences beyond the single-scalar ToUnicode helper.

Map/shape against the original font, then use the shaped IDs when [subsetting](Font-Subsetting). Do not shape the output subset: layout tables and normal Unicode cmap coverage are absent.

See [Kerning](Kerning), [Font Metrics](Font-Metrics), and [Compatibility](Compatibility).
