# Advanced Features

OpenFontSharp exposes parsed OpenType data for application-defined rendering and layout. Table access is not a promise of complete support for every table version or a built-in renderer.

## Color layers and palettes

```csharp
if (!font.IsTrimmed() && font.COLRTable is { } layers && font.CPALTable is { } palettes)
    Console.WriteLine("Color layer and palette tables are loaded.");
```

`typeface.GetColorLayers(glyphId)` returns COLR v0 layers (glyph ID and palette index; `0xFFFF` is the foreground colour) and `PaletteCount` / `GetPalette(index)` return CPAL v0/v1 colours in BGRA order. Rendering is not provided. COLR v1 fonts load normally (outlines, metrics, cmap) and `typeface.ColorTableVersion` reports `1`, but v1 paint graphs are not interpreted; only compatible v0 records are returned, otherwise the list is empty. COLR/CPAL data is optional and can be unloaded during trimming. The cached `HasColorTable()` flag can remain set after data is unloaded; check the actual tables.

## SVG and bitmap glyphs

```csharp
if (!font.IsTrimmed() && font.HasSvgTable())
{
    var output = new System.Text.StringBuilder();
    font.ReadSvgContent(font.GetGlyphIndex('A'), output);
    Console.WriteLine(output.ToString());
}

if (!font.IsTrimmed() && font.IsBitmapFont)
{
    using var output = new MemoryStream();
    font.ReadBitmapContent(font.GetGlyph(font.GetGlyphIndex('A')), output);
    byte[] encodedImage = output.ToArray();
}
```

The selected glyph may not have an SVG document; output can remain empty. Bitmap methods copy encoded image data rather than render pixels. Bitmap support and legacy image-format decoders are incomplete. Cached format flags are not proof that image data is currently loaded.

## Mathematical data

```csharp
if (font.MathConsts is { } constants)
{
    ushort integral = font.GetGlyphIndex(0x222B);
    var glyphMath = font.GetGlyph(integral).MathGlyphInfo;
    Console.WriteLine(glyphMath is null ? "No glyph math data" : "Glyph math data available");
}
```

MATH constants and glyph information can be absent. `GetMathGlyphInfo(id)` requires a loaded MATH glyph array and a valid index. Layout decisions and mathematical typesetting are supplied by your application.

## Variable fonts

The reader has parsers for variation-related tables, including fvar, gvar, STAT, cvar, HVAR, MVAR, and avar. Some paths are incomplete, and tables are not all retained as public Typeface objects. There is no documented complete arbitrary-axis-instance rendering workflow.

`ReadFlags.Variation` does not enable a special loading mode: the flags are currently reserved. TrueType variable-font subsetting retains the **default instance** unless you pass axis coordinates to `FontSubsetter.Subset`, which produces a static instance (see [Font Subsetting](Font-Subsetting)). CFF2 fonts are read and subset to their default instance only, written as static CFF1.

## Style and coverage

```csharp
var selection = new OS2FsSelection(font.OS2Table.fsSelection);
Console.WriteLine($"Bold: {selection.IsBold}; italic: {selection.IsItalic}");
var style = font.TranslateOS2FontStyle();
var width = TypefaceExtensions.TranslateOS2WidthClass(font.OS2Table.usWidthClass);
bool mapsA = font.Languages.ContainGlyphForUnicode('A');
```

Language tag arrays and GSUB/GPOS script lists can be null when undeclared. Coverage declarations do not replace actual glyph lookup. The width helper retains its legacy behavior: values of 9 or greater return `Unknown`.

## Trim and restore

Trimming replaces glyphs with layout-only copies and unloads outlines and related data. IDs, bounds, and advances remain usable. Keep the first non-null ticket and restore using the original font in a fresh stream; check `IsTrimmed()` afterward because header mismatch leaves it trimmed.

See [Typeface API](Typeface-API), [Reading Fonts](Reading-Fonts), and [Compatibility](Compatibility) for the full example and nullable contracts.
