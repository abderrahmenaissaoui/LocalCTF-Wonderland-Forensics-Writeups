# The Late Insider: Author's Writeup

**Author:** Incendio
**Category:** Forensics (Steganography)
**Difficulty:** Medium

---

## Description

> The White Rabbit is late again, and in his hurry he sent a portrait of himself to someone outside Wonderland. It looks like any other profile photo, but it carries a little more weight than it should. Find out who he really is.
>
> Flag format: `securinets_fst{<fullnamewithoutspaces>_<phone>_<email>}`.

**Attachment:** `Picture.png`

---

## Why the challenge is built this way

The Wonderland brief describes the White Rabbit as *"the initial anomaly leaving encrypted clues and constantly changing execution deadlines"*. I wanted a challenge where a player has to slow down in a place that is built to make them rush.

The description says the portrait "carries a little more weight than it should". Almost everyone will read that as "a file is appended to this image" and type `binwalk` before anything else. That reflex is the first trap: the output is short, it shows no archive and no second image, and there is nothing to extract. A beginner may stop there. A good investigator asks what each of those few lines actually is.

The real clue is one custom metadata tag. It asks a question whose answer is visible in the picture itself (the rabbit holds a pocket watch). The answer is the password of a hidden payload.

The second trap is at the end. The payload looks like a QR code, but it is a **Data Matrix**. The usual tool, `zbarimg`, silently reads nothing. The player has to notice that the failure is about their assumption, not about the file.

The chain is:

> Metadata question -> password -> OpenStego payload -> Data Matrix -> vCard -> flag

---

## Walkthrough

### Step 1: Try the quickest, most common stego test

The most common image trick is plain LSB embedding, and it costs a few seconds. A hit here would save everything else, so I run it first.

```bash
zsteg Picture.png
```

```text
b1,rgb,lsb,xy       .. text: ")lL=lP(kl"
b1,bgr,lsb,xy       .. text: "U$I/eTuN3"
b1,r,lsb,xy         .. text: "B1nN}%~8bC(|Bumpl00g"
b1,g,lsb,xy         .. text: "7Hy2Js_2"
b1,b,lsb,xy         .. text: "5/j <ca1"
```

Only short, random fragments come back and no readable sentence on any channel. This does not prove the image is clean. An **encrypted** payload looks exactly like noise, so I keep this result in mind for later.

---

### Step 2: Read the basic metadata

The file is larger than the original portrait. Unexplained extra size is the first sign that something was added to a file. Metadata is cheap to read and often holds the author's hints, so I look before going deeper.

```bash
exiftool Picture.png
```

```text
ExifTool Version Number         : 13.64
File Name                       : Picture.png
File Size                       : 875 kB
File Type                       : PNG
File Type Extension             : png
MIME Type                       : image/png
Image Width                     : 768
Image Height                    : 1024
Bit Depth                       : 8
Color Type                      : RGB
Compression                     : Deflate/Inflate
Filter                          : Adaptive
Interlace                       : Noninterlaced
Exif Byte Order                 : Little-endian (Intel, II)
Image Size                      : 768x1024
Megapixels                      : 0.786
```

Nothing useful is displayed. One line is odd, though: **"Exif Byte Order"** means an EXIF block exists, yet not a single EXIF tag is printed. I write that down and move on to the other obvious theory, an appended file.

---

### Step 3: Look for embedded or appended files with binwalk

Since the extra size suggests something was added, `binwalk` is the fastest way to test the "appended file" theory. It scans for known file signatures.

```bash
binwalk Picture.png
```

```text
DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             PNG image, 768 x 1024, 8-bit/color RGB, non-interlaced
41            0x29            TIFF image data, little-endian offset of first image directory: 8
109           0x6D            Zlib compressed data, compressed
```

This is not much, and that is the point. There is no ZIP, no second image and no archive. Three hits, one at a time:

| Offset | Hit | What it really is |
|---|---|---|
| `0x0` | PNG image | The file's own header. Expected, tells us nothing new. |
| `0x6D` | Zlib compressed data | The compressed pixels of the PNG (the IDAT chunks). Normal. |
| `0x29` | TIFF image data | **Suspicious.** A PNG has no reason to contain a TIFF, but this is how EXIF metadata is stored, and it sits right after the PNG header. It matches the "Exif Byte Order" line from Step 2. |

So the "appended file" theory is dead. The one lead is the TIFF structure, and it points at the metadata.

---

### Step 4: Make exiftool show everything

`binwalk` says a metadata structure exists at offset `0x29`, but my first `exiftool` run printed nothing for it. Those two facts contradict each other, and the contradiction is the clue: something is in the metadata, but exiftool does not show it by default. By default it only prints tags it knows (camera model, date, GPS and so on). A custom tag invented by the author is unknown to it, so it stays hidden.

I do not switch tools. I run the same tool with options that make it show everything:

```bash
exiftool -a -u -G1 -v3 Picture.png
```

Relevant part of the output:

```text
PNG eXIf (56 bytes):
      0029: 49 49 2a 00 08 00 00 00 01 00 ee ee 02 00 1e 00 [II*.............]
      0039: 00 00 1a 00 00 00 00 00 00 00 57 68 61 74 20 61 [..........What a]
      0049: 6d 20 49 20 68 6f 6c 64 69 6e 67 20 69 6e 20 6d [m I holding in m]
      0059: 79 20 68 61 6e 64 3f 00                         [y hand?.]
  + [TIFF directory]
  | ExifByteOrder = II
  | + [IFD0 directory with 1 entries, Little-endian]
  | | 0)  Exif_0xeeee = What am I holding in my hand?
PNG IDAT (27 chunks, total 874427 bytes)
PNG IEND (end of image)
```

Why these options:

- `-u` shows **unknown tags**. This is the important one, because a tag made up by the author is exactly what exiftool hides by default.
- `-a` shows duplicate tags, so nothing is hidden because another tag shares its name.
- `-G1` shows which group or chunk each tag comes from, so I can see it lives in the `eXIf` chunk that `binwalk` pointed to (offset `0x29`).
- `-v3` shows the raw bytes of each chunk. Even if exiftool could not interpret a tag, I could still read the bytes myself.

I prefer this to a hex editor because it keeps the chunks and tags readable, and the hex dump comes with it anyway.

The `eXIf` chunk holds a custom tag `0xeeee` with the text **"What am I holding in my hand?"**. It is a deliberate password question. It also explains Step 1: the payload is encrypted, so it looks like noise.

---

### Step 5: Answer the question and pick the tool

The answer to the question is in the picture. The rabbit holds a **pocket watch**, so the answer is **clock**.

At this point I have three facts:

1. The pixel data looks like noise (Step 1), so the payload is encrypted or at least scattered.
2. The author left a password question in the metadata (Step 4).
3. There is no appended file (Step 3), so the data must be inside the pixels.

That points to a password-based image steganography tool. **OpenStego** is the standard choice for PNG files with a passphrase, so I use it with `clock` as the password:

```bash
java -jar openstego.jar extract -sf Picture.png -xd out/ -p clock
ls -la out/
```

```text
Extracted file: out/infos.gif
total 12
drwxr-xr-x  2 player player 4096 Nov 26 15:40 .
drwxr-xr-x 15 player player 4096 Nov 26 15:40 ..
-rw-r--r--  1 player player 3563 Nov 26 15:40 infos.gif
```

A wrong password gives an error instead of garbage:

```text
Embedded data is corrupt OR invalid password has been provided OR no algorithm found which can handle the given stego file
```

---

### Step 6: Analyze the extracted GIF (the second trap)

At a glance, `infos.gif` looks like a QR code, so the natural reflex is to scan it with `zbarimg`:

```bash
zbarimg infos.gif
```

```text
scanned 0 barcode symbols from 1 images in 0 seconds

WARNING: barcode data was not detected in some image(s)
Things to check:
  - is the barcode type supported? Currently supported symbologies are:
	. EAN/UPC (EAN-13, EAN-8, EAN-2, EAN-5, UPC-A, UPC-E, ISBN-10, ISBN-13)
	. DataBar, DataBar Expanded
	. Code 128
	. Code 93
	. Code 39
	. Codabar
	. Interleaved 2 of 5
	. QR code
	. SQ code
  ...
```

It finds nothing. A failed tool does not mean the file is empty. It means my assumption about the file may be wrong, so I stop and examine the image instead of throwing more decoders at it. First I check whether the GIF is animated, in case the code is split over frames:

```bash
identify infos.gif
```

```text
infos.gif GIF 256x256 256x256+0+0 8-bit sRGB 4c 3563B 0.000u 0:00.000
```

It is a single 256x256 frame, so there is nothing to combine. Now I look at the picture itself. There are **no three corner squares** that every QR code has. Instead there is a solid L-shaped border on two sides and a dotted, alternating border on the other two. That is the signature of a **Data Matrix**, a 2D code that `zbar` does not support. Its supported list (shown above) contains QR but no Data Matrix.

---

### Step 7: Decode the Data Matrix

`zxing-cpp` supports Data Matrix, Aztec, PDF417, MaxiCode and Micro QR, so a single tool covers every candidate. I install it in a virtual environment to avoid pip's system restrictions:

```bash
python3 -m venv ~/venv && source ~/venv/bin/activate
pip install zxing-cpp pillow
```

```text
Successfully installed pillow-11.3.0 zxing-cpp-3.2.0
```

Then I save the decoder as a file (writing it in a file avoids indentation problems in the terminal):

```python
import zxingcpp
from PIL import Image, ImageOps

im = Image.open('infos.gif').convert('L')
im = ImageOps.expand(im, border=40, fill=255).resize((1024, 1024), Image.NEAREST)

for name, img in [('normal', im), ('inverted', ImageOps.invert(im))]:
    res = zxingcpp.read_barcodes(img)
    print(name, len(res), 'results')
    for r in res:
        print(name, r.format, repr(r.text))
```

How the script works:

- It opens the GIF and converts it to grayscale, because decoders only need light and dark values.
- It adds a white border of 40 pixels (the "quiet zone"). Decoders need this empty margin to find the edges of the code.
- It upscales the image to 1024x1024 with nearest-neighbor resizing, which enlarges the modules (the little squares) without blurring them.
- It tries both the normal and the inverted image, in case the code is light on dark.
- `zxingcpp.read_barcodes()` tries every supported format and returns the detected format and the decoded text.

```bash
python3 dec.py
```

```text
normal 1 results
normal Data Matrix 'BEGIN:VCARD\r\nVERSION:3.0\r\nFN;CHARSET=UTF-8:bunny ben labiadh\r\nN;CHARSET=UTF-8:ben labiadh;bunny;;;\r\nTEL;TYPE=HOME,VOICE:0099-1212-12120\r\nEMAIL:bunnylabiadh@securinets.tn\r\nORG;CHARSET=UTF-8:Wonderland Logistics\r\nTITLE;CHARSET=UTF-8:Punctuality Officer\r\nBDAY:20030101\r\nEND:VCARD'
inverted 1 results
inverted Data Matrix 'BEGIN:VCARD\r\nVERSION:3.0\r\n ... (same content)
```

The code is a Data Matrix, and it decodes to a vCard (a digital contact card):

| Field | Value |
|---|---|
| FN (full name) | `bunny ben labiadh` |
| TEL | `0099-1212-12120` |
| EMAIL | `bunnylabiadh@securinets.tn` |
| ORG | Wonderland Logistics |
| TITLE | Punctuality Officer |

---

### Step 8: Build the flag

The flag format is `securinets_fst{<fullnamewithoutspaces>_<phone>_<email>}`. I remove the spaces from the full name (`bunny ben labiadh` becomes `bunnybenlabiadh`) and keep the phone number and email exactly as they appear on the card, joined by underscores.

---

## Bonus: other decoders, and seeing the matrix

If `zxing-cpp` is not an option, these also read Data Matrix:

- **`dmtxread`**: `sudo apt install libdmtx-utils`, then `dmtxread infos.gif`. If it fails, add a white border and upscale the image first.
- **`pylibdmtx`**: the Python wrapper of the same library (`pip install pylibdmtx`).
- **ZXing online decoder**: https://zxing.org/w/decode.jspx
- **A phone** with Google Lens or a barcode-scanner app. The built-in iPhone camera usually reads only QR codes.

These do **not** work: `zbar` (no Data Matrix support) and OpenCV's `QRCodeDetector` (QR only).

To understand why `zbar` failed, it helps to see the code. A small helper (`dmview.py`) crops the white border, finds the module size and prints the matrix with block characters:

```text
infos.gif: 64x64 modules, 3px per module

█ █▄▀▄▀ █ ▀▄█ ▀▄█▄▀ █ █ █▄█ ▀ ▀▄█▄█▄▀ ▀▄▀▄█ ▀ █▄█ ▀▄█▄█ █▄▀▄█▄█▄
█▀  █▄█ █ ▄██▄▀▄██▀█▀▄ ▀▀▀   ▄ ▄██  █  ▄██  ▄█▀▄█▄▄ █▀▄▄ ▀ █▀▄█▄
█ ▄▀ ▀ ▄  ▄▄▄▀█▄█▀▄▀▄ ███▀█ ██▀▄█▄▄█ ▄ ▀ ██▄ ▀▄▄██▀█▀ █  ▀▀ ▀█▄▄
...
regions: 4x4, each 16x16 modules (border included)
```

The same script saves `matrix_annotated.png`, where the solid **L** (the finder pattern) is red, the alternating **timing pattern** is green and the data is black. The 64x64 symbol is made of 4x4 regions, each with its own red L and green edge. There are no corner squares and no bars. That is exactly the structure `zbar` does not know how to read.

---

## Flag

```text
securinets_fst{bunnybenlabiadh_0099-1212-12120_bunnylabiadh@securinets.tn}
```

---

## Conclusion

The solve chain is:

> `zsteg` noise -> `exiftool` shows an odd EXIF block -> `binwalk` points at the TIFF/metadata -> `exiftool -a -u -G1 -v3` reveals the question -> "clock" -> OpenStego -> `infos.gif` -> Data Matrix -> vCard -> flag

What the challenge is meant to teach:

- **Unexplained file size is a lead, not a conclusion.** Here the extra weight is data inside the pixels, not an appended file.
- **Do not trust the first reflex.** Most players think of `binwalk` first. Its short output (header, metadata, compressed pixels) proves that nothing is appended. A tool that finds little is still evidence.
- **Read tool output hit by hit** and ask what each result is. The odd TIFF line pointed straight at the metadata chunk holding the clue.
- **Default output hides what the tool does not recognize.** Unknown tags like `0xeeee` only appear with options such as `-u`.
- **Noise is not emptiness.** Encrypted payloads look like noise, so a password hint in the metadata decides the direction.
- **A failing tool is evidence about your assumptions.** When `zbar` returns nothing, the useful question is "what is this image really?", not "which other decoder can I try?".
- **Not every 2D code is a QR code.** Data Matrix, Aztec and PDF417 exist, and a multi-format decoder such as `zxing-cpp` covers them all.
- **Stego challenges often end in a contact record.** The final answer comes from reading the decoded data carefully and following the flag format exactly.