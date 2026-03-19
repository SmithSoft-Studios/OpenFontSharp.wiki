# Typeface API

The `Typeface` class is the core object returned by `OpenFontReader.Read()`. It provides access to all font data: metadata, metrics, glyphs, kerning, and OpenType layout tables.

---

## Metadata

```csharp
string name = typeface.Name;              // Font family name (e.g., "Roboto")
string style = typeface.FontSubFamily;    // Style (e.g., "Regular", "Bold Italic")
string psName = typeface.PostScriptName;  // PostScript name
string version = typeface.VersionString;  // Version string
string uniqueId = typeface.UniqueFontIden; // Unique identifier
```

## Font Detection

```csharp
bool isTtf = typeface.HasTtfOutline;  // TrueType outlines (glyf table)
bool isCff = typeface.IsCffFont;      // PostScript outlines (CFF table)
bool isBitmap = typeface.IsBitmapFont; // Bitmap glyphs (CBDT/CBLC)
```

---

## Metrics

### Global Metrics

```csharp
ushort upm = typeface.UnitsPerEm;       // Design units per em (1000 or 2048)
short ascender = typeface.Ascender;      // Ascender height (font units)
short descender = typeface.Descender;    // Descender depth (font units, negative)
short lineGap = typeface.LineGap;        // Line gap

// Windows clipping metrics
ushort winAscent = typeface.ClipedAscender;
ushort winDescent = typeface.ClipedDescender;

// Bounding box
Bounds bounds = typeface.Bounds;
// bounds.XMin, bounds.YMin, bounds.XMax, bounds.YMax

// Underline
short underlinePos = typeface.UnderlinePosition;
```

### Per-Glyph Metrics

```csharp
ushort glyphId = typeface.GetGlyphIndex('A');

// Advance width
ushort advance = typeface.GetAdvanceWidthFromGlyphIndex(glyphId);

// Left side bearing
short lsb = typeface.GetLeftSideBearing(glyphId);
```

### Scaling

```csharp
// Scale factor for target pixel size
float scale = typeface.CalculateScaleToPixel(16f);

// Scale factor from point size
float scale = typeface.CalculateScaleToPixelFromPointSize(12f);

// Convert points to pixels
float pixels = Typeface.ConvPointsToPixels(12f);
```

### Line Spacing

```csharp
// Recommended line spacing
int spacing = typeface.CalculateRecommendLineSpacing();

// With choice info
int spacing = typeface.CalculateRecommendLineSpacing(out LineSpacingChoice choice);
// choice = TypoMetric, Windows, or Mac

// Specific line spacing choice
int typoSpacing = typeface.CalculateLineSpacing(LineSpacingChoice.TypoMetric);
int winSpacing = typeface.CalculateLineSpacing(LineSpacingChoice.Windows);

// Maximum line clip height
int maxClip = typeface.CalculateMaxLineClipHeight();

// Check if USE_TYPO_METRICS flag is set
bool useTypo = typeface.RecommendToUseTypoMetricsForLineSpacing();
```

---

## Glyph Access

### Unicode to Glyph Mapping

```csharp
// Simple lookup
ushort glyphId = typeface.GetGlyphIndex('A');        // Returns 0 if not found
ushort glyphId = typeface.GetGlyphIndex(0x1F600);    // Emoji codepoint

// Contextual lookup (for ligatures)
ushort glyphId = typeface.GetGlyphIndex('f', 'i', out bool skipNext);
// If ligature exists: returns fi-ligature glyph, skipNext = true
```

### Glyph Data

```csharp
Glyph glyph = typeface.GetGlyph(glyphId);

// Bounding box
short minX = glyph.MinX;
short minY = glyph.MinY;
short maxX = glyph.MaxX;
short maxY = glyph.MaxY;

// Advance width
ushort advance = glyph.OriginalAdvanceWidth;

// Glyph class
GlyphClassKind glyphClass = glyph.GlyphClass;
// Base, Ligature, Mark, Component

// TrueType outlines (null if CFF font or trimmed)
ushort[] endPoints = glyph.EndPoints;         // Contour end indices
GlyphPointF[] points = glyph.GlyphPoints;    // On/off curve points
byte[] instructions = glyph.GlyphInstructions; // TrueType hinting bytecode
```

### Glyph Names

```csharp
// Get PostScript glyph name
string name = typeface.GetGlyphName(glyphId); // e.g., "A", "fi", "space"

// Look up glyph by name
Glyph glyph = typeface.GetGlyphByName("ampersand");
ushort glyphId = typeface.GetGlyphIndexByName("fi");

// Enumerate all glyph names
foreach (var map in typeface.GetGlyphNameIter())
{
    Console.WriteLine($"Glyph {map.GlyphIndex}: {map.GlyphName}");
}
```

### Unicode Coverage

```csharp
// Collect all supported Unicode codepoints
var unicodes = new List<uint>();
typeface.CollectUnicode(unicodes);
Console.WriteLine($"Supports {unicodes.Count} characters");

// Platform-specific with glyph index mapping
var unicodes = new List<uint>();
var glyphIndices = new List<ushort>();
typeface.CollectUnicode(platform: 3, unicodes, glyphIndices);
```

---

## Kerning

```csharp
// Get kerning distance between two glyphs
short kern = typeface.GetKernDistance(leftGlyphId, rightGlyphId);
// Negative = tighter, positive = looser

// Enumerate all kerning pairs
IReadOnlyList<KerningPair> pairs = typeface.GetAllKerningPairs();
foreach (var pair in pairs)
{
    Console.WriteLine($"  {pair.LeftGlyphId} + {pair.RightGlyphId} = {pair.Value} ({pair.Source})");
}
```

```csharp
public readonly record struct KerningPair(
    ushort LeftGlyphId,
    ushort RightGlyphId,
    short Value,
    KerningSource Source);  // KernTable or GPOS

public enum KerningSource { KernTable, GPOS }
```

---

## OpenType Tables

Direct access to parsed table objects:

```csharp
OS2Table os2 = typeface.OS2Table;        // OS/2 metrics and style
Cmap cmap = typeface.CmapTable;          // Character map
Kern kern = typeface.KernTable;          // Legacy kerning
Gasp gasp = typeface.GaspTable;          // Grid-fitting
HorizontalHeader hhea = typeface.HheaTable;
MaxProfile maxp = typeface.MaxProfile;
PostTable post = typeface.PostTable;

// Advanced layout
GSUB gsub = typeface.GSUBTable;          // Glyph substitution
GPOS gpos = typeface.GPOSTable;         // Glyph positioning

// Color
COLR colr = typeface.COLRTable;         // Color layers
CPAL cpal = typeface.CPALTable;         // Color palettes
```

---

## Style Detection

```csharp
TranslatedOS2FontStyle style = typeface.TranslateOS2FontStyle();

bool isBold = (style & TranslatedOS2FontStyle.BOLD) != 0;
bool isItalic = (style & TranslatedOS2FontStyle.ITALIC) != 0;
bool isOblique = (style & TranslatedOS2FontStyle.OBLIQUE) != 0;

// Width class
OS2WidthClass width = Typeface.TranslateOS2WidthClass(typeface.OS2Table.usWidthClass);
// UltraCondensed, Condensed, Normal, Expanded, etc.
```

---

## Font Data

```csharp
// Get original font bytes (if retained during read)
byte[] data = typeface.GetOriginalFontData();

// Whitespace width
ushort spaceWidth = typeface.GetWhitespaceWidth();
```

---

## Memory Optimization (Trim/Restore)

For applications that only need layout metrics (not full glyph outlines), trim the typeface to reduce memory:

```csharp
// Trim: discard glyph outlines, keep only essential layout data
RestoreTicket ticket = typeface.TrimDown();

bool isTrimmed = typeface.IsTrimmed();  // true
TrimMode mode = typeface.GetTrimMode(); // EssentailLayoutInfo

// Later: restore full data when needed
using var stream = File.OpenRead("font.ttf");
typeface.RestoreUp(ticket, stream);

// Or with explicit reader
typeface.RestoreUp(ticket, new OpenFontReader(), stream);
```

---

## Custom Key Storage

Attach an integer key to a typeface for application-specific tracking:

```csharp
int key = Typeface.SetCustomTypefaceKey(typeface, 42);
int stored = Typeface.GetCustomTypefaceKey(typeface); // 42
```

---

## See Also

- [Reading Fonts](Reading-Fonts) -- Loading font files
- [Kerning](Kerning) -- Detailed kerning guide
- [Font Metrics](Font-Metrics) -- Text measurement
- [Advanced Features](Advanced-Features) -- Color fonts, SVG, variable fonts
