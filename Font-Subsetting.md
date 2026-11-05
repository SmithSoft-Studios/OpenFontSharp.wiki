# Font Subsetting

`FontSubsetter` keeps requested glyphs, glyph zero (`.notdef`), and transitive TrueType composite components. It copies outline records without re-encoding and returns an old-to-new glyph ID map.

**Use case:** glyph-addressed font embedding in PDFs. Output is not a drop-in font for ordinary Unicode rendering: subset `cmap` has only a terminator mapping, and layout tables are dropped. Map and shape against the original font first.

## Example

```csharp
using OpenFontSharp;
using OpenFontSharp.Subsetting;

byte[] bytes = File.ReadAllBytes("Roboto-Regular.ttf");
var font = new OpenFontReader().Read(new MemoryStream(bytes))
    ?? throw new InvalidOperationException("The font could not be decoded.");

// Simple BMP text; for shaped text, collect the shaped glyph IDs instead.
var used = "Hello".Select(c => font.GetGlyphIndex(c)).ToHashSet();
if (used.Contains(0))
    throw new InvalidOperationException("The font does not cover the text.");

var result = FontSubsetter.Subset(bytes, used);
ushort Remap(ushort oldId) =>
    result.GlyphIdMap.Count == 0 ? oldId : result.GlyphIdMap[oldId];
Console.WriteLine($"{result.OriginalGlyphCount} -> {result.RetainedGlyphCount}");
Console.WriteLine($"H uses subset glyph {Remap(font.GetGlyphIndex('H'))}");
File.WriteAllBytes("Hello-subset.ttf", result.FontData);
```

## Inputs and results

| Input | Result |
|---|---|
| TrueType TTF | Supported |
| TrueType variable font | Default instance; variation tables dropped |
| Name-keyed CFF OTF | Supported; subroutines kept whole |
| CID-keyed CFF | Supported; used CIDs, Font DICTs and FDSelect (formats 0/3) kept; subroutines kept whole |
| Deprecated `seac` glyphs | `NotSupportedException` |
| CFF2 | `NotSupportedException` |
| TTC/OTC bytes | Supply a zero-based member index |
| Parsed collection member | Supported using retained standalone member bytes |
| WOFF1 wrapping TrueType or supported CFF | Decoded and subset |
| WOFF2 | Converted with `Woff2Converter`, then subset; needs the host Brotli hook; collections excluded |
| Unrecognized data or typeface without retained source bytes | `NotSupportedException` |

Overloads:

```csharp
FontSubsetter.Subset(fontBytes, usedGlyphIds);
FontSubsetter.Subset(collectionBytes, fontIndex, usedGlyphIds);
FontSubsetter.Subset(typeface, usedGlyphIds);
```

Output is plain TrueType sfnt or CFF `OTTO`, never WOFF. When the whole font is retained, `GlyphIdMap` is empty and IDs are unchanged. Certain recognized sfnt inputs without usable outline tables are also returned whole. Check the result rather than assuming a reduction.

`SubsetResult` contains `FontData`, `GlyphIdMap`, `RetainedGlyphCount`, `OriginalGlyphCount`, and `SubsetPrefix`. A generated prefix is six uppercase letters **plus `+`**, such as `ABCDEF+`; it is empty for an unchanged font. `GenerateSubsetPrefix()` is public and uses thread-safe `Random.Shared`.

## Tables and dependencies

- Retains relevant metrics, naming, OS/2 licensing bits, and TrueType hinting tables.
- Rebuilds outlines, glyph metrics, offsets, glyph counts, and checksums including `head.checkSumAdjustment`.
- Makes `post` version 3 without names; CFF charset names survive.
- Reduces `cmap` to the terminator-only table and drops GSUB/GPOS/GDEF/kern.
- Resolves TrueType composite dependencies from source bytes inside the subsetter.

`GlyphCollector.Collect` only gathers the initial valid IDs and glyph zero from the parsed model. It does **not** resolve raw composite references; you do not need to call it before subsetting.

`TtfWriter` is a public low-level sfnt serializer with `TtfWriter()`, `TtfWriter(uint)`, `AddTable`, and `Build`. It sorts tables, aligns data, and writes checksums; callers remain responsible for supplying semantically consistent table data.

## PDF integration

```csharp
string pdfFontName = result.SubsetPrefix + (font.PostScriptName ?? "EmbeddedFont");
```

Do not add another `+`. Your PDF writer chooses the appropriate font stream/dictionaries for TrueType versus CFF, remaps content IDs, provides width entries and CID-to-GID mapping where needed, and embeds a ToUnicode stream. See [Font Metrics](Font-Metrics) for a single-BMP-scalar mapping example.

Respect font licenses and embedding permissions. Size reduction depends on the retained glyphs, hinting, and retained CFF subroutines; no percentage is guaranteed.
