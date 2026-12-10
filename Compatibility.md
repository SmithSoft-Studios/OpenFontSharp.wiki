# Compatibility and version 1.4.0

The nullable/XML cleanup for [issue #9](https://github.com/SmithSoft-Studios/OpenFontSharp/issues/9) preserves public CLR signatures and valid-font runtime behavior. Accurate nullable reference annotations are nevertheless **source-visible changes**: consumers compiling with nullable warnings-as-errors may need guards.

## Optional state

- Reader results can be null when decoding fails or no collection member is selected.
- Typeface filenames and undeclared name records can be null.
- Collection previews have null member-specific `NameEntry` and `OS2Table`.
- CFF, bitmap, and trimmed glyphs can have null TrueType arrays.
- Non-CFF or trimmed glyphs have no loaded CFF data.
- Layout, color, MATH, language, and version-specific table data can be absent.
- Decompression delegates are optional host configuration, not automatically installed decoders.
- Repeated trimming returns null; keep the first restoration ticket.

Do not replace absence with fabricated tables or empty outline arrays. Empty loaded data and unavailable data mean different things. Internal parser/interpreter state is guarded at its loading/setup boundary; direct construction of a table does not load it.

## Migration example

```csharp
using OpenFontSharp;

var font = new OpenFontReader().Read(File.OpenRead("Font.ttf"))
    ?? throw new InvalidOperationException("The font could not be decoded.");
var glyph = font.GetGlyph(font.GetGlyphIndex('A'));
if (glyph.GlyphPoints is { } points && glyph.EndPoints is { } ends)
    Console.WriteLine($"{points.Length} points, {ends.Length} contours");
else if (glyph.GetCff1GlyphData() is { } cff)
    Console.WriteLine(cff.Name ?? "(unnamed CFF glyph)");
```

Avoid blanket null-forgiving operators in consumers. Format-specific operations retain preconditions, including a loaded post table for underline/name enumeration, MATH data for direct math-array access, and untrimmed bitmap data for image reading.

## Verification

- Release build: zero nullable and XML documentation warnings.
- All 62 solution tests pass, including an initially failing warning regression test, optional-data tests, trim/restore, and README workflows.
- Public/protected CLR surface comparison matches 1,681 entries.
- Package clean-consumer checks validate installation, XML documentation, font reading, and subset round trip.
- Fourteen unrelated pre-existing warnings remain: two `CS0219`, one `CS0414`, and eleven `CS0649`. None were suppressed.

See the [detailed compatibility document](https://github.com/SmithSoft-Studios/OpenFontSharp/blob/main/docs/COMPATIBILITY.md) and [changelog](https://github.com/SmithSoft-Studios/OpenFontSharp/blob/main/CHANGELOG.md).

## Unchanged limitations

Read flags do not restrict loading. WOFF2 collections are not supported. GPOS positioning is opt-in and limited to PairPos and MarkBasePos; there is no complete complex layout. COLR v1 paint graphs are not interpreted (v1 fonts do load), CFF2 is reduced to its default instance only, and TrueType axis instancing needs the explicit coordinate overload. FontInfo measurement is legacy character-indexed. Subsets omit layout tables by default; opt in with `includeLayoutTables: true` for supported GSUB ligatures, GPOS format-1 kern lookups and GDEF GlyphClassDef formats 1/2. Unicode cmap coverage is also opt-in.

The library license is **MIT**, not the previously incorrect wiki LGPL label. Upstream component notices and font licenses remain applicable.
