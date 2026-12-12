# Reading Fonts

## Standalone font

```csharp
using OpenFontSharp;

var reader = new OpenFontReader();
var font = reader.Read(File.OpenRead("Roboto-Regular.ttf"))
    ?? throw new InvalidOperationException("The font could not be decoded.");
```

Supply a readable, seekable stream. The reader closes it, so use a new stream for each operation. You can pass `new MemoryStream(fontBytes)` instead of a file stream.

`Read` returns null for a collection without a selected member offset or when a decoding path fails. Invalid/unsupported data can also throw; a null check is not a replacement for application error handling.

## Preview and collections

`ReadPreview` reads names, classification, language coverage, and script lists without loading glyph outlines.

```csharp
var preview = reader.ReadPreview(File.OpenRead("Fonts.ttc"))
    ?? throw new InvalidOperationException("The preview could not be decoded.");

if (!preview.IsFontCollection)
    throw new InvalidOperationException("Expected a collection.");

for (int i = 0; i < preview.MemberCount; i++)
    Console.WriteLine($"{i}: {preview.GetMember(i).Name}");

int offset = preview.GetMember(0).ActualStreamOffset;
var member = reader.Read(File.OpenRead("Fonts.ttc"), offset)
    ?? throw new InvalidOperationException("The member could not be decoded.");
```

Call `MemberCount` and `GetMember` only on collections. A collection-level preview has null `NameEntry` and `OS2Table`; inspect its members instead. Convenience preview strings such as `PostScriptName` return an empty string when unavailable.

Name-table convenience properties prefer Windows US English, then other English, Mac English, and the first decodable record. `NameEntry.NameRecords` exposes every raw platform, encoding, language, name ID and decoded value. Unicode names use UTF-16BE; supported Macintosh code pages are decoded, and Windows legacy CJK encodings 2-6 are skipped.

The original bytes retained for a parsed collection member are extracted as a standalone sfnt font, so subsetting the member does not embed a broken slice of the collection.

## ReadFlags

`Full`, `Name`, `Metrics`, `AdvancedLayout`, and `Variation` exist, but the current implementation does not use them to restrict loading. Do not rely on flags for partial-read performance. Use `ReadPreview` for lightweight metadata.

## WOFF1

Configure the host decoder once at startup:

```csharp
using System.IO.Compression;
using OpenFontSharp.WebFont;

WoffDefaultZlibDecompressFunc.DecompressHandler = (compressed, output) =>
{
    using var input = new MemoryStream(compressed);
    using var zlib = new ZLibStream(input, CompressionMode.Decompress);
    zlib.ReadExactly(output);
    return true;
};
```

Then use `Read` with a new WOFF stream. The byte-based WOFF1 subsetter uses built-in .NET zlib decoding and does not require this hook.

WOFF2 needs a host Brotli hook (`Woff2DefaultBrotliDecompressFunc.DecompressHandler`; `System.IO.Compression.BrotliStream` works). `Woff2Converter.ToSfnt(woff2Bytes)` returns plain TTF/OTF bytes, reconstructing transformed `glyf`, `loca` and `hmtx`, and `OpenFontReader` and `FontSubsetter` use it. WOFF2 collections are not supported.

## Table access and detection

The reader detects container signatures internally. `OpenFontReader.IsWoff`, `IsWoff2`, and `IsTtcf` are **not public methods**.

Public table access includes OS/2, optional GSUB/GPOS and COLR/CPAL, and mathematical glyph data. Parsing a table is not a guarantee of complete rendering support. Some tables and parser helpers are internal; use the [API Reference](API-Reference) and shipped XML documentation rather than assuming every parsed table is public.

See [Typeface API](Typeface-API), [Advanced Features](Advanced-Features), and [Compatibility](Compatibility).
