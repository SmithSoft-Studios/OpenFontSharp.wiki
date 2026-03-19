# Reading Fonts

OpenFontSharp reads fonts through the `OpenFontReader` class, which supports TTF, OTF, WOFF, WOFF2, and TTC formats.

---

## Basic Font Reading

```csharp
using OpenFontSharp;

var reader = new OpenFontReader();
using var stream = File.OpenRead("MyFont.ttf");
Typeface typeface = reader.Read(stream);
```

### From Byte Array

```csharp
byte[] fontData = File.ReadAllBytes("MyFont.ttf");
using var stream = new MemoryStream(fontData);
Typeface typeface = reader.Read(stream);
```

### Read Flags

Control which tables are parsed for performance optimization:

```csharp
// Full read (default) -- all tables
var typeface = reader.Read(stream, readFlags: ReadFlags.Full);

// Name only -- fast metadata extraction
var typeface = reader.Read(stream, readFlags: ReadFlags.Name);

// Metrics only -- for measurement without outlines
var typeface = reader.Read(stream, readFlags: ReadFlags.Metrics);

// Advanced layout -- GSUB/GPOS/GDEF for shaping
var typeface = reader.Read(stream, readFlags: ReadFlags.AdvancedLayout);
```

```csharp
[Flags]
public enum ReadFlags
{
    Full = 0,              // Load all tables
    Name = 1,              // Only name table
    Metrics = 1 << 2,      // Only metrics tables
    AdvancedLayout = 1 << 3, // GSUB/GPOS/GDEF
    Variation = 1 << 4     // Variation tables (FVAR, GVAR, etc.)
}
```

---

## Font Preview (Fast Metadata)

For quick inspection without full parsing, use `ReadPreview`:

```csharp
PreviewFontInfo preview = reader.ReadPreview(stream);

Console.WriteLine($"Name: {preview.Name}");
Console.WriteLine($"Style: {preview.SubFamilyName}");
Console.WriteLine($"PostScript: {preview.PostScriptName}");
Console.WriteLine($"Version: {preview.VersionString}");
Console.WriteLine($"Weight: {preview.WeightClass}");  // 400 = Regular, 700 = Bold
Console.WriteLine($"Width: {preview.WidthClass}");

// Style flags
Console.WriteLine($"Bold: {preview.OS2FsSelection.IsBold}");
Console.WriteLine($"Italic: {preview.OS2FsSelection.IsItalic}");
Console.WriteLine($"Regular: {preview.OS2FsSelection.IsRegular}");
Console.WriteLine($"Oblique: {preview.OS2FsSelection.IsOblique}");

// Web font detection
Console.WriteLine($"Is web font: {preview.IsWebFont}");
```

---

## TrueType Collections (TTC)

TTC files contain multiple fonts. Use `ReadPreview` to enumerate members:

```csharp
var preview = reader.ReadPreview(stream);

if (preview.IsFontCollection)
{
    Console.WriteLine($"Font collection with {preview.MemberCount} fonts:");

    for (int i = 0; i < preview.MemberCount; i++)
    {
        var member = preview.GetMember(i);
        Console.WriteLine($"  [{i}] {member.Name} {member.SubFamilyName}");
    }

    // Read a specific font from the collection
    var member0 = preview.GetMember(0);
    stream.Position = 0; // Reset stream
    var typeface = reader.Read(stream, member0.ActualStreamOffset);
}
```

---

## WOFF and WOFF2

WOFF/WOFF2 fonts are automatically detected and decompressed:

```csharp
// Works exactly the same as TTF
using var stream = File.OpenRead("font.woff2");
var typeface = reader.Read(stream);

// Detection helpers
byte[] header = new byte[4];
stream.Read(header, 0, 4);
bool isWoff = OpenFontReader.IsWoff(
    BitConverter.ToUInt16(header, 0),
    BitConverter.ToUInt16(header, 2));
bool isWoff2 = OpenFontReader.IsWoff2(
    BitConverter.ToUInt16(header, 0),
    BitConverter.ToUInt16(header, 2));
```

---

## Font Format Detection

```csharp
// Check format before reading
byte[] header = new byte[4];
stream.Read(header, 0, 4);
ushort u1 = BitConverter.ToUInt16(header, 0);
ushort u2 = BitConverter.ToUInt16(header, 2);

bool isTtc = OpenFontReader.IsTtcf(u1, u2);   // TrueType Collection
bool isWoff = OpenFontReader.IsWoff(u1, u2);   // WOFF 1.0
bool isWoff2 = OpenFontReader.IsWoff2(u1, u2); // WOFF 2.0
```

---

## Parsed Tables

OpenFontSharp parses all standard OpenType tables:

### Essential Tables
| Table | Description |
|-------|-------------|
| `head` | Font header (version, bounds, units per em) |
| `hhea` | Horizontal metrics header |
| `maxp` | Maximum profile (glyph count) |
| `OS/2` | Metrics, weight, width, style flags |
| `name` | Font naming strings |
| `cmap` | Character-to-glyph mapping |
| `hmtx` | Per-glyph horizontal metrics |
| `post` | PostScript names and glyph names |
| `glyf`/`loca` | TrueType glyph outlines |
| `CFF` | PostScript (CFF) outlines |

### Advanced Layout
| Table | Description |
|-------|-------------|
| `GSUB` | Glyph substitution (ligatures, alternates) |
| `GPOS` | Glyph positioning (kerning, marks) |
| `GDEF` | Glyph definitions (classes) |
| `BASE` | Baseline alignment |
| `JSTF` | Justification |
| `kern` | Legacy kerning |

### Variation Tables
| Table | Description |
|-------|-------------|
| `FVAR` | Font variation axes |
| `GVAR` | Glyph variations |
| `STAT` | Style attributes |
| `CVAR` | CVT variations |
| `HVAR` | Horizontal metrics variations |
| `MVAR` | Metrics variations |
| `AVAR` | Axis variations |

### Special Tables
| Table | Description |
|-------|-------------|
| `COLR`/`CPAL` | Color fonts |
| `SVG` | SVG glyph outlines |
| `MATH` | Mathematical typesetting |
| `CBDT`/`CBLC` | Embedded bitmap glyphs |
| `gasp` | Grid-fitting and scan conversion |

---

## Error Handling

```csharp
try
{
    var typeface = reader.Read(stream);
}
catch (OpenFontNotSupportedException ex)
{
    // Font format not recognized or not supported
    Console.WriteLine($"Unsupported font: {ex.Message}");
}
catch (OpenFontException ex)
{
    // Parse error in font data
    Console.WriteLine($"Font error: {ex.Message}");
}
```

---

## See Also

- [Typeface API](Typeface-API) -- Working with loaded fonts
- [Font Metrics](Font-Metrics) -- Text measurement
- [Advanced Features](Advanced-Features) -- Color fonts, variable fonts
