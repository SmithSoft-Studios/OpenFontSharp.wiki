# API Reference

This is a **public API overview**, not a complete listing of every low-level table member. Version 1.4.0 ships XML documentation in `lib/net10.0/OpenFontSharp.xml`; use IntelliSense and the [source](https://github.com/SmithSoft-Studios/OpenFontSharp/tree/main/src/OpenFontSharp) for detailed parameters, returns, exceptions, and format preconditions.

## Reading and core data

| API | Contract |
|---|---|
| `OpenFontReader.Read(Stream, int, ReadFlags)` | Returns `Typeface?`; closes the stream; member offset selects a collection font |
| `OpenFontReader.ReadPreview(Stream)` | Returns `PreviewFontInfo?`; closes the stream |
| `Typeface.GetGlyphIndex(int)` | Unicode cmap lookup; zero means unmapped |
| `GetGlyphIndex(int, int, out bool)` | Variation-selector sequence lookup, not GSUB ligature shaping |
| `Typeface.GetGlyph(ushort)` | Glyph lookup with glyph-zero fallback for out-of-range IDs |
| `GetAdvanceWidthFromGlyphIndex`, `GetLeftSideBearing` | Horizontal metrics in font design units |
| `GetGlyphName` | Nullable PostScript glyph name |
| `GetGlyphByName`, `GetGlyphIndexByName`, `GetGlyphNameIter` | Name lookup/enumeration with format-specific preconditions |
| `GetKernDistance`, `GetAllKerningPairs` | Legacy kern only, not GPOS enumeration |
| `GetColorLayers`, `PaletteCount`, `GetPalette`, `ColorTableVersion` | Read-only COLR v0 layers (v1 fonts load, paint graphs ignored) and CPAL v0/v1 palettes (no rendering) |
| `GetOriginalFontData` | Nullable retained source bytes; collection member becomes standalone sfnt |
| `TrimDown`, `RestoreUp`, `IsTrimmed`, `GetTrimMode` | Extension methods for retention; trim ticket is nullable on repeated trim |

`ReadFlags` values exist but currently do not restrict loading. Signature detection helpers are internal, not public `OpenFontReader.IsWoff/IsWoff2/IsTtcf` methods.

`PreviewFontInfo` has optional names and member-specific tables. Use `MemberCount` and `GetMember` only when `IsFontCollection` is true. See [Reading Fonts](Reading-Fonts).

`Glyph` exposes `GlyphIndex`, `Bounds`, `OriginalAdvanceWidth`, nullable `EndPoints` / `GlyphPoints`, `GlyphClass`, `HasGlyphInstructions`, `IsCffGlyph`, nullable `GetCff1GlyphData`, and optional `MathGlyphInfo`. Its instruction buffer is internal.

`GlyphNameMap` uses public fields `glyphIndex` and nullable `glyphName`. `Bounds` and `GlyphPointF` describe outlines in design units. `IGlyphTranslator` receives move, line, quadratic/cubic curve, and contour callbacks.

## Subsetting namespace

| API | Contract |
|---|---|
| `FontSubsetter.Subset(byte[], ISet<ushort>)` | Standalone sfnt, WOFF1, or WOFF2 (needs the host Brotli hook) |
| `Woff2Converter.ToSfnt(byte[])` | Standalone WOFF2 to plain TTF/OTF bytes |
| `FontSubsetter.Subset(byte[], int, ISet<ushort>)` | Indexed collection member |
| `FontSubsetter.Subset(Typeface, ISet<ushort>)` | Uses retained original bytes |
| `FontSubsetter.GenerateSubsetPrefix()` | Six uppercase letters followed by `+` |
| `GlyphCollector.Collect` | Initial valid glyph IDs and glyph zero; raw composites resolved by subsetter |
| `TtfWriter`, `AddTable`, `Build` | Low-level sfnt serialization; caller supplies consistent tables |

`SubsetResult.FontData` is standalone TrueType or CFF sfnt. `GlyphIdMap` remaps old IDs; empty means unchanged IDs. Counts describe original/retained glyphs. `SubsetPrefix` is empty for an unchanged font.

See [Font Subsetting](Font-Subsetting) for format exceptions, dropped layout/variation tables, and glyph-addressed embedding requirements.

## Shaping namespace

- `BasicLatinShaper.Shape(Typeface, string)` returns `ShapingResult` with `GlyphIds`, design-unit `Advances`, and `RequiresComplexShaping`.
- `ScriptDetector.RequiresComplexShaping(string)` / `(ReadOnlySpan<char>)` flag selected script ranges, not all unsupported layouts.
- The basic shaper uses UTF-16 characters, available GSUB substitutions, and legacy kern by default. GPOS pair and mark positioning is opt-in through `ShapingOptions.EnableGposPositioning`. It does not do bidi, full complex shaping, or source clusters.

See [Text Shaping](Text-Shaping).

## Metrics namespace

- `FontLoader.LoadFromFile`, `LoadFromBytes`, and `FromTypeface` return `FontInfo`.
- `FontInfo.GlyphWidths` is glyph-ID indexed; `XHeight` is currently zero from the loader.
- `TextMeasurer.MeasureWidth(Typeface, string, double)` maps Unicode runes without shaping or kerning.
- The `FontInfo` measurement overload is legacy character-indexed, **not** a cmap-based measurement method.
- `ToUnicodeCMapBuilder.Build` accepts a scalar or a scalar sequence per CID (`IDictionary<int, int>` or a sequence overload), including supplementary code points, and writes UTF-16BE `bfchar`/`bfrange` blocks of at most 100 entries.

See [Font Metrics](Font-Metrics).

## Other public surfaces

OS/2, optional GSUB/GPOS, COLR/CPAL, MATH, language coverage, and CFF data have detailed XML documentation. A parsed table does not imply complete rendering support. Many parser-state tables remain internal.

`OS2FsSelection` wraps raw selection bits; `TranslatedOS2FontStyle` is a separate translated mask. `LineSpacingChoice`, `TrimMode`, `GlyphClassKind`, `OS2WidthClass`, and `KerningSource` preserve their existing names/values. Convenience kerning currently reports only `KerningSource.KernTable`, even though `GPOS` exists in the enum.

See [Typeface API](Typeface-API), [Advanced Features](Advanced-Features), and [Compatibility](Compatibility) for nullable metadata and legacy helper behavior.
