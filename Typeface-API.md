# Typeface API

`OpenFontReader.Read` returns `Typeface?`. Check the result before using it. The shipped XML documentation is the detailed API reference; this page covers common workflows.

## Metadata and metrics

- `Name`, `FontSubFamily`, `PostScriptName`, `VersionString`, `UniqueFontIden`, and application-assigned `Filename` are nullable strings.
- `GlyphCount` includes glyph zero, the missing-glyph entry.
- `UnitsPerEm`, `Bounds`, `Ascender`, `Descender`, and `LineGap` use font design units.
- `ClipedAscender` / `ClipedDescender` preserve their historical spelling and expose Windows clipping metrics.
- `UnderlinePosition` requires a loaded post table.
- `GetAdvanceWidthFromGlyphIndex` and `GetLeftSideBearing` access glyph-indexed horizontal metrics.

`CalculateScaleToPixel(size)` divides by units per em. `CalculateScaleToPixelFromPointSize(points, dpi)` first converts points using 72 points per inch; negative/omitted resolution uses `Typeface.DefaultDpi` (initially 96).

Line-spacing overloads differ:

| Method | Actual behavior |
|---|---|
| `CalculateRecommendLineSpacing()` | Windows ascent plus descent (clipping height) |
| `CalculateRecommendLineSpacing(out choice)` | Typographic ascent minus descent plus gap; choice is always `TypoMetric` |
| `CalculateLineSpacing(choice)` | Requested convention; Mac adds signed hhea descent as stored |
| `CalculateMaxLineClipHeight()` | Windows ascent plus descent |

## Character mapping and outlines

```csharp
ushort id = font.GetGlyphIndex('A'); // Zero when unmapped.
Glyph glyph = font.GetGlyph(id);    // Out-of-range IDs fall back to glyph zero.
if (glyph.GlyphPoints is { } points && glyph.EndPoints is { } ends)
{
    Console.WriteLine($"{points.Length} points, {ends.Length} contours");
    // An application-defined IGlyphTranslator can receive TrueType commands:
    // translator.Read(points, ends, font.CalculateScaleToPixel(24));
}
else if (glyph.GetCff1GlyphData() is { } cff)
{
    Console.WriteLine(cff.Name ?? "(unnamed CFF glyph)");
}
```

`GlyphPoints` and `EndPoints` are nullable for CFF, bitmap, and trimmed glyphs. Empty loaded TrueType arrays are different from missing data. `Glyph.GlyphInstructions` is internal; the public `HasGlyphInstructions` checks whether its buffer is loaded.

`GetGlyphIndex(int)` accepts a Unicode scalar value, including supplementary values supported by the font's cmap. The overload taking a following code point handles **Unicode variation-selector sequences**, not GSUB `fi` ligatures. `skipNextCodepoint` indicates that the sequence consumed the following scalar.

`CollectUnicode` appends character codes; its platform overload appends parallel glyph IDs. Counts may reflect multiple subtables rather than unique Unicode coverage.

## Names

`GetGlyphName(id)` returns `string?`. `GetGlyphIndexByName` returns zero when unknown; `GetGlyphByName` falls back to glyph zero. Non-CFF name enumeration requires a loaded post table.

```csharp
foreach (var map in font.GetGlyphNameIter())
    Console.WriteLine($"{map.glyphIndex}: {map.glyphName}");
```

`GlyphNameMap` uses lowercase public fields, not `GlyphIndex` / `GlyphName` properties. Its name field can be null.

## Public versus internal tables

Public surfaces include `OS2Table`, optional `GSUBTable`, `GPOSTable`, `COLRTable`, `CPALTable`, `MathConsts`, `Glyph.MathGlyphInfo`, and `Languages`.

`CmapTable`, `KernTable`, `GaspTable`, `HheaTable`, `MaxProfile`, and `PostTable` are internal Typeface members. Use mapping, metrics, and kerning methods instead of trying to access them from a consumer project. `GetOS2Table()` and `GetNameEntry()` are public extension methods for direct access to those tables.

`TypefaceExtensions.TranslateOS2WidthClass(rawWidth)` preserves a legacy rule returning `Unknown` for values of 9 or greater. It is not a static method on `Typeface`.

Application keys are also extension-container static methods:

```csharp
TypefaceExtensions.SetCustomTypefaceKey(font, 42);
int key = TypefaceExtensions.GetCustomTypefaceKey(font);
```

## Original bytes and retention

`GetOriginalFontData()` returns `byte[]?` when source bytes were retained. Collection member bytes are extracted as standalone sfnt data.

```csharp
var ticket = font.TrimDown();
if (ticket is not null)
{
    // Bounds, glyph IDs, and horizontal advance metrics remain usable.
    font.RestoreUp(ticket, File.OpenRead("Roboto-Regular.ttf"));
    if (font.IsTrimmed())
        throw new InvalidOperationException("The original font did not restore.");
}
```

Keep the first non-null ticket: calling `TrimDown` again returns null. Restore with a new stream from the same original font. A header mismatch leaves the typeface trimmed. Format flags can remain set after trimming; check actual optional data and trim state before reading outlines or images.

See [Compatibility](Compatibility), [Kerning](Kerning), and [Advanced Features](Advanced-Features).
