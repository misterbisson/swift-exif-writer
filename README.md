# swift-exif-writer

Writes the place a photograph was made into the file's EXIF, **without
decoding or re-encoding the picture**. The encoded picture is never read.
Only the few bytes of metadata that hold the position change. Where the
file's XMP packet states the position too, that copy is changed with it.

Swift, Foundation only. No ImageIO, so it builds on macOS, iOS and Linux.

```swift
import ExifWriter

let bixby = GPSPosition(latitude: 36.371389, longitude: -121.901944)!
try ExifGPS.setPosition(bixby, inFileAt: url, as: .tiff)

try ExifGPS.position(inFileAt: url, as: .tiff)      // the position, or nil
try ExifGPS.setPosition(nil, inFileAt: url, as: .tiff)   // take it out

try ExifGPS.setPosition(bixby, inFileAt: other, as: .png)
try ExifGPS.setPosition(bixby, inFileAt: phone, as: .heic)
```

And, in a TIFF, the text its EXIF states: what made the picture, through
what lens, and when.

```swift
try ExifText.set([.model: "Nikon FE2", .dateTimeOriginal: "2019:07:04 22:30:00",
                  .offsetTimeOriginal: "+02:00"],
                 removing: [.make], inFileAt: url, as: .tiff)

try ExifText.text(of: .model, inFileAt: url, as: .tiff)   // "Nikon FE2", or nil
```

## Why

Apple's `CGImageDestinationCopyImageSource` rewrites a file's metadata
without re-encoding it, and for a JPEG that includes the GPS block. For a
TIFF and a HEIC it reports success and leaves the block as it was (measured
on macOS 27.0.1). The other route ImageIO offers is to decode the picture
and encode it again. That is lossy for a HEIC, and for a TIFF it means
everything else in the file has to be carried across on purpose.

[ExifTool](https://exiftool.org) does this properly, and is a Perl program,
which an app cannot always ship. This is the one part of that job, in
Swift, checked against ExifTool.

## Formats

| Format | Status |
| --- | --- |
| TIFF | Written and read |
| PNG | Written and read |
| HEIC | Written and read, and given EXIF where it has none |

The caller says which format a file is. Most cameras' raw files are TIFF
structures too, and nothing in their first bytes tells them from a TIFF, so
this does not guess. **Do not hand it a raw file as `.tiff`.**

## What it changes

The four tags that are the position: latitude, longitude, and the letter
that signs each. Altitude, the time of the fix, the direction the camera
faced and everything else in the GPS block are carried across as they were.

**And the same position in the XMP packet, where the packet states one.**
A file can say where it was made a second time, as `exif:GPSLatitude` and
`exif:GPSLongitude` in its XMP. Some say it only there: Lightroom Classic
exports a PNG with its position in the packet and no EXIF at all. Setting a
position changes the packet's copy to agree, and taking one out takes it
out of both.

**A packet that states no position is left as the bytes it was**, and no
packet is made for a file that has none. The one exception is a PNG's
packet with something after its closing line, which is cut off (below). That is what ExifTool does: EXIF
is where a position belongs, and a second copy is kept in step only where
somebody already put one.

Reading gives the EXIF's position, and the packet's where the EXIF has
none. To know which said it, or whether a file somebody else wrote says two
different places, ask for them apart:

```swift
let stated = try ExifGPS.positions(inFileAt: url, as: .png)
stated.exif    // what the EXIF's GPS block states
stated.xmp     // what the XMP packet states
```

## How

EXIF is a TIFF structure wherever it is kept: a TIFF file is one, a PNG
holds one in its `eXIf` chunk, and a HEIC holds one as an item. Nothing that is already in that structure
moves. It is full of offsets counted from its first byte, and some are in
places a general reader cannot find, so it is never rebuilt:

- A new GPS block is written at the end of the file, and the four bytes
  that point at the block are changed.
- Where the first directory has no pointer to a block, a copy of that
  directory with one added goes at the end too, and the four bytes in the
  header that point at the directory are changed.
- A block this library wrote is the last thing in the structure. Writing
  again cuts it off and writes the new one in the same place, so a second
  write does not grow the file.

The first write adds a few hundred bytes.

**A TIFF is edited where it stands.** The new block is written first and
the pointer to it last, so an interrupted write leaves the picture and the
rest of the metadata readable. If you need all or nothing, write into a
copy and move it into place.

**A PNG is written whole to a new file, which then takes its place.** Its
EXIF chunk grows, or a new one goes in before the picture's data, and every
other chunk is carried across as the bytes it was, but for the packet's
where the packet changes. A PNG that had no EXIF,
given a position and then relieved of it, is byte for byte the file it
started as. EXIF found after the picture's data is moved before it, where
the format asks for it and where ExifTool puts it.

**A HEIC is written whole to a new file too.** Its EXIF is an item in the
file's data box, and another box holds every item's offset from the start
of the file. So the EXIF is replaced where it lies, what follows it sits
further along, the data box is given its new length, and every offset that
pointed past the EXIF is moved by the difference. That is how ExifTool does
it. Every other item is carried across as the bytes it was. An AVIF is laid
out the same way and has not been tried.

**A HEIC with no EXIF is given an item**, as ExifTool gives one: an entry in
the item list, hidden as ImageIO marks a metadata item, a `cdsc` reference
saying it describes the primary picture, and an entry in the item locations
pointing at its bytes, which go last in the file in a data box of their
own. The box that lists the items grows by those three entries, and every
offset that pointed past it moves by as much. No item's bytes move within
the file. The item holds the position and the GPS block's version, and
nothing else. ImageIO writes such a HEIC when it is given a picture with no
metadata, or with an XMP packet alone (measured on macOS 27, 2026-12-16).

### The XMP packet

The packet is not parsed into a tree and written out again, which would
change its quoting, its order and its white space. It is read as far as
finding where the position's text lies, and that text alone is replaced or
cut out.

- **The position is found** as an attribute of a top-level
  `rdf:Description` or as an element inside one, under whatever prefix the
  packet gives the EXIF namespace. Lightroom writes attributes, ExifTool
  and ImageIO write elements.
- **It is written as XMP spells a coordinate**, `36,22.283340N`: degrees,
  then minutes to a millionth, then the hemisphere. A value found as a bare
  number, which ImageIO can write, is written back in XMP's form, and a
  hemisphere held apart in `exif:GPSLatitudeRef` is made to agree.
- **In a PNG** the packet is the text of an `iTXt` chunk, which is rebuilt
  with its new length and checksum where it was.
- **In a HEIC** the packet is an item, replaced the way the EXIF item is.
  It is the picture's own: the item that describes the primary picture.
  An iPhone's HEIC holds a second packet for its HDR gain map, often listed
  first, and ImageIO reads the primary's. One that describes no picture in
  particular is taken where it is the only one, and two for the picture are
  refused. This library makes no packet for a HEIC that has none, but a
  caller that has one to give can add it (`HEICFile.addingPacket`), as an
  EXIF item is added: an item that says it holds `application/rdf+xml` and
  describes the picture, as ImageIO lists one.
- **In a TIFF** the packet is changed where it lies when it fits: a packet
  ends in white space for the purpose, and a shorter position leaves more
  of it. Where it does not fit, the packet is written again at the end of
  the file, with room for any position, and the eight bytes that say where
  it is and how long are changed. That happens once. The packet it replaces
  stays in the bytes, unreferenced.
- **The packet ends at its closing line**, `<?xpacket end=…?>`. When
  ImageIO copies a PNG and the packet comes out shorter, it keeps the
  chunk's length and leaves the end of the old packet after that line
  (measured on macOS 27.0.1: 201 bytes of one). Those bytes are text, tags
  the file stated before, and ExifTool reads them. They are not read here.
- **What follows a PNG's packet is cut off on any write**, whether or not
  the packet states a position, and with nil too. It is not the packet, and
  it can hold a position the file no longer states. White space alone is
  left. So a call that finds no position to change can still change a PNG,
  and says so by returning true.
- **`ExifGPS.cutWhatFollowsThePacket` does only that**, for an app that has
  just written a PNG through ImageIO and has no position to set. It gives
  the file no EXIF it did not have.

## Text

`ExifText` sets and takes out the text tags of a TIFF's first directory and
of the EXIF directory it points at: `Make`, `Model`, `Software`,
`DateTimeOriginal`, `DateTimeDigitized`, the three offsets from UTC,
`LensMake`, `LensModel` and a few more (`ExifTag`).

**Why.** The same copy of ImageIO's that leaves a TIFF's GPS block alone
does not write the rest of what it was handed either. Measured on macOS
27.0.1, on a TIFF ImageIO wrote stating nothing and one stating a
different value for each tag, with the call returning true both times:

| Tag | File states none | File states another value |
| --- | --- | --- |
| `Model`, `LensModel` | written | old value kept |
| `DateTimeOriginal`, `OffsetTimeOriginal` | not written | removed |
| `DateTimeDigitized` | not written | old value kept |
| `Orientation` | | replaced |
| `Make`, `LensMake`, asked to be taken out | | kept |

**Whose call this was.** The copy this repository's own test makes
(`testWhatImageIOsCopyLeftIsSetRight`, which prints what the copy left on
every run): each value handed in through
`CGImageMetadataSetValueMatchingImageProperty`, a date in EXIF's form, and
the directories read afterwards by ExifTool. Another call gave another
answer: a digitized date handed in XMP's form replaced the one the file
stated. Every TIFF ImageIO writes states an orientation, so there was no
file without one to try.

**Read the directories, not ImageIO.** The dates the copy keeps out of the
EXIF it does write to the packet, as `photoshop:DateCreated` and
`xmp:CreateDate`, and ImageIO reading the file back gives a date the EXIF
lacks out of the packet. Through ImageIO both dates look written by a copy
that wrote neither. This table said so itself until it was read again with
ExifTool. `ExifText.text(of:)` reads the directory.

**So a caller that copies a TIFF through ImageIO sets every tag it means
afterwards**, and not only the ones this table calls wrong, with the
position. A tag that already holds the value costs nothing.

**The list is closed.** A caller cannot name a tag by its number. The same
directories hold the tags that say where the picture's data is, and a
caller that could take any tag out could take those.

**How**, by the rules the position follows:

- A value no longer than the one it replaces is written where that one
  lies. A date is always the same length, so changing one changes those
  bytes and nothing else.
- **A shorter value keeps the room the longer one had.** It is written with
  zeros after it and its entry goes on saying the old length, as a camera
  pads a name. The longer value fits again when it comes back, so changing
  a name back and forth costs what changing it once did.
- **Not where another directory keeps a value in the same bytes**, which
  would change both. Every directory that can be found is read for that:
  each page, and each page's EXIF directory, GPS block, interoperability
  directory and sub-directories. Where a pointer leads somewhere no
  directory can be read, nothing is written over and the value goes at
  the end.
- A longer value goes at the end, and the eight bytes of its entry that
  say how long it is and where are changed.
- A tag the directory did not have makes it one entry longer, so the
  directory is written again at the end and the four bytes that point at
  it are changed. A file with no EXIF directory gets one, which says its
  version and nothing else.
- A tag taken out makes the directory shorter where it stands. **An EXIF
  directory left saying nothing goes**, by taking its pointer out of the
  first directory, as ExifTool takes one out. Its version alone is
  nothing.
- **A GPS block that was the last thing in the file still is.** It is
  moved along and what is new is written before it, so the next position
  still does not grow the file.

Text is written as UTF-8, which is what ExifTool and ImageIO write and
read.

## Limits

- **Text is written for a TIFF and not for a PNG or a HEIC**, which are
  refused. Their EXIF is the same structure inside a chunk or an item.
- **Text is written to the EXIF alone.** A packet can state the same thing
  a second time, as `tiff:Model` or `exif:DateTimeOriginal`, and for text
  the packet is not read and not changed. A file whose packet states it
  comes out saying two things unless whatever writes the packet keeps it in
  step. This is not what the library does for a position.
- **A new EXIF directory states its version and nothing else.** ExifTool
  starts one with `FlashpixVersion` and a `ColorSpace` of uncalibrated,
  and its validation asks for both. The second is a statement about the
  picture's colour that nobody made.
- **Adding a tag, taking it out and adding it again grows the file every
  time round**, without end. A directory that lost a tag is shorter where
  it stands, and the next tag it gains sends a fresh copy of it to the end
  all the same: nothing in the file says the room after it is free.
  Measured on a built file, `OffsetTimeOriginal` and `LensModel` added to
  an EXIF directory of one tag, taken out and added again: 68 bytes a
  round, the directory and the two values. A caller that copies through
  ImageIO on every save meets this, because the copy takes
  `DateTimeOriginal` and `OffsetTimeOriginal` out each time. A value does keep its room, and a
  date and a position do not grow the file.
- **A value a camera maker's notes keep in the same bytes as a text tag
  would be written over.** The notes are laid out as each maker chose and
  are not read. No file has been seen to do this.
- **A text write cut short can cost the position.** Where a GPS block is
  the last thing in the file and something new goes at the end, the block
  is cut off first and written again after it. Write into a copy and move
  it into place where that matters.

- **A packet that cannot be read is a reason to refuse the file**, because
  what it states is then not known, and writing the EXIF alone could leave
  the file saying two places. That covers a packet that is compressed,
  which a PNG and a HEIC allow and XMP asks writers not to do, one that is
  not UTF-8, one that is not XML, and a position held as something other
  than plain text. Nothing is changed.
- **A position in a nested structure or under another namespace is not the
  file's position** and is left alone. So is one an app keeps under a
  namespace of its own.
- **What lies after a TIFF's or a HEIC's packet is neither read nor
  changed.** ImageIO has been seen to leave such bytes in a PNG only, and
  only a PNG's are cut. ExifTool reads whole tags out of them, and warns
  that their namespaces are out of scope.
- **A PNG's packet in an old-style text chunk is not read.** Some tools
  have written XMP as a `tEXt` or `zTXt` "raw profile". Only the `iTXt`
  chunk the XMP specification names is.
- **Set a PNG's position after ImageIO has copied the file, not before.**
  `CGImageDestinationCopyImageSource` rewrites a PNG's EXIF. On macOS
  27.0.1, a copy made with metadata that said nothing of the position
  brought one out with its latitude and without its longitude, whoever had
  written it. A TIFF and a HEIC come through the same copy with their
  position intact.
- **A HEIC the item can't be added to is refused**: one that names no
  primary picture, one whose last box runs to the end of the file, or one
  with an item's bytes inside the boxes that list items. Taking the position
  out of EXIF that said nothing else leaves the item saying nothing, because
  this does not take an item out. A HEIC that holds a sequence of pictures
  is refused too.
- **BigTIFF is refused**, and so is a file that would pass 4 GB.
- **It is a writer, not a scrubber.** A block that was replaced and was not
  the last thing in the file stays in the bytes, unreferenced. So does a
  TIFF's packet that was moved. Do not use this to remove a location from a file
  you are about to publish.
- A position is kept to a millionth of a second of arc. Apple's ImageIO
  gives any file's position back to a ten-thousandth of a minute, about
  18 cm, whoever wrote it.

## How it is checked

- **By hand-built files** in both byte orders, where the tests know where
  every byte is: only the pointer bytes change in what was already there.
- **Against ExifTool**, both ways round. ExifTool reads the position this
  wrote and reports every other tag, and a digest of the picture's data, as
  they were. This reads what ExifTool wrote. ExifTool's validation finds
  nothing wrong with a file from here that it does not find wrong with one
  it wrote itself. Where a file's packet stated a position, ExifTool reads
  the EXIF's and the packet's apart and both are the one set.
- **The packet on its own**, on packets laid out as Lightroom, ExifTool and
  ImageIO each lay one out: set, the packet is the same packet built from
  the new values, byte for byte, and taken out, the same packet built from
  none.
- **Against ImageIO**, on macOS, on TIFFs, PNGs and HEICs ImageIO wrote: 8
  and 16 bits, compressed and not, a TIFF of more than one page, a PNG with
  no metadata at all. It reads the position, the same decoded picture and
  the same properties. And on a TIFF, a PNG and a HEIC whose packet ImageIO
  wrote with the position in it: after each write ImageIO still reads what
  else the packet says, moved or not. A HEIC ImageIO wrote with no metadata,
  given a packet, is read with that packet and the same picture.
- **A HEIC's layouts**, on boxes built by hand: EXIF before the picture and
  after it, the item list before the data and after it, each version of
  the box that holds the offsets, offsets from a base, eight-byte offsets,
  a 64-bit data box, each with no EXIF to be given an item, and with no
  packet to be given one.

The HEICs kept here were written by ImageIO: three small ones beside the
tests, and a 24 megapixel one converted from a camera's JPEG. **Sixteen
iPhone HEICs** (iPhone XS to iPhone 17 Pro Max, iOS 13 to 26, each later
written into by Lightroom Classic, and most holding a gain map's packet
beside the picture's) have been through the test on your own photographs
below, on copies.

CI runs all of it on macOS and the first two on Linux, and fails if
ExifTool is missing.

- **The text**, the same three ways: on hand-built TIFFs in both byte
  orders, where only the bytes that should change do; against ExifTool
  both ways round, with every other tag, the position and the digest of
  the picture as they were; and against ImageIO, on TIFFs it wrote, of 8
  and 16 bits, compressed, and of two pages. One test is the use this was
  written for: ImageIO's copy is handed a camera, a lens and a time, the
  text and the position are set in the file it wrote, and the directories
  hold every one, ImageIO reads every one, the same picture, and the
  packet the copy wrote. ExifTool reads the same file, because ImageIO's
  reading cannot vouch for a date. A file with a second page that keeps a
  value in the first page's bytes is built by hand: ImageIO keeps each
  page's text apart.

### On your own photographs

A repository cannot hold your photographs, so there is a test that takes
them from you:

```sh
EXIF_WRITER_REAL_FILES=/path/to/a/folder swift test --filter RealFileTests
```

Each file is copied to the temporary directory and only the copy is
touched. Needs ExifTool.

The text tags have a test of the same kind, for the TIFFs in the folder:

```sh
EXIF_WRITER_REAL_FILES=/path/to/a/folder swift test --filter RealFileTests/testTextOnTIFFsOfYourOwn
```

What the author's own scans did not cover: all 230 TIFFs already had an
EXIF directory, none arrived with a GPS block as its last thing, and none
had a second page. So a file with no EXIF directory getting one has met
built files and files ImageIO wrote, and no real scan.

The block staying last has met real scans, on a block this library wrote.
The test sets a position in each copy and then a longer name, and checks
that the next position does not grow the file. A last block some other
writer made has met no real file.

To learn only which files would be refused, and why, there is a quicker
one that writes nothing and needs no ExifTool:

```sh
EXIF_WRITER_REAL_FILES=/path/to/a/folder swift test --filter RealFileTests/testWhichWouldBeRefused
```

## Installing

```swift
.package(url: "https://github.com/misterbisson/swift-exif-writer", from: "0.1.0")
```

## Licence

MIT.
