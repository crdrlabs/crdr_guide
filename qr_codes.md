# QR Codes

## Basic information

### Minimum size

QR width should be at least a tenth of the distance from which it will be
scanned.  Thus, for a business card, 25mm is fine.  For a wall poster, more
like 100mm.

### QR Version

"Version number" in QR codes is just how many modules wide.  The term modules
is used to avoid confusion when scaling for display where a module may be
several pixels wide.  The formula for width in modules is

```
17 + 4 * v
```

Max "version" is 40.

Thus

| v | QR code modules |
| - | --------------- |
| 1 | 21x21 |
| 2 | 25x25 |
| 3 | 29x29 |
| ... | ... |
| 40 | 177x177 |

Beware overly large codes--they are harder to scan reliably.

### Border

There should be a blank border around the QR code of 4 modules on every side.

### Error correction level

Reed-solomon error correction guards against QR code damage.

| Level        | Error Margin | Maximum byte capacity (version 40--177x177) |
| ------------ | ------------ | ------------------------------------------- |
| L (low)      |           7% | 7089 |
| M (medium)   |          15% | 5596 |
| Q (quartile) |          25% | 3993 |
| H (high)     |          30% | 3057 |

Keep in mind that opting for high error correction can result in increasing the
number of modules, resulting in a decrease in module area in a way that
significantly increases the vulnerability of each module.  In some cases, it
may be better to go with a lower version (thus larger module area).

### Type of data

If you can constrain to numeric or (uppercase) alphanumeric only, you can
encode more into a given QR code.

For example, in the smallest QR code (level 1, i.e. 21x21), you can not fit
`http://google.com/` (which is 18 characters), but you can fit
`HTTP://GOOGLE.COM/`...

| Data type    | Characters allowed        | How many characters (smallest QR) |
| ------------ | ------------------------- | --------------------------------- |
| NUMERIC      | 0-9                       | 41 |
| ALPHANUMERIC | A-Z, 0-9, SPC, `$%*+-./:` | 25 |
| BINARY       | Any 8-bit characters      | 17 |

## Encoding

```
qrencode -o output.png "https://example.com"
```

## Decoding

```
zbarimg -q --raw screenshot.png
```
