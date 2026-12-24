# Laser Engraving Guide

## Machinery

* Laser: Genmitsu L8 20W (400mm x 400mm bed)

## General advice

* Scan wood against the grain, not with the grain
* Preview before sending
* Focus on surface for engraving, lower for cutting
* Air assist: off (or low) for engraving, high for cutting
  * Use the dial on the printer, s/w control doesn't do anything
* Use holding tabs to keep stuff from separating during print
* Use overscan (3-5mm) to avoid distortion due to acceleration

## Engraving text

* Engrave first, then contour

### Engrave settings

* Step Settings:
  * Mode: Constant power
  * Scan mode: Full sweep
  * Line spacing: 0.13
  * Sample interval: 0.035
  * Dot width correction: 0.035
  * Bidirectional scan offset: 0
* Laser:
  * Power: 36%
  * Power mode: Dynamic(M4)
  * Engrave speed: 6000
* Post processing:
  * Overscan: yes
    * Automatic or manual at 5mm
  * Optimize path: yes
    * Allow flipping: no
    * Merge scanlines: yes

### Contour settings

* Step Settings:
  * Cut side: centerline
  * Overcut: 0
* Laser:
  * Power: 85%
  * Power mode: Dynamic(M4)
  * Engrave speed: 6000
* Post processing:
  * Optimize path: yes
  * Merge lines: yes

## Engraving images

* TBD
* Use variable power

## Materials

### Wood

* If cutting, consider solid hardwood rather than plywood
* Darker wood often works well, e.g. Cherry, Cedar, Alder, Mahogany
* Cleanup with sanding and/or IPA

### Paper

* It's OK to print tests on regular paper
* When ready to press, use dye sublimation paper
  * Currently using Hiipoo brand sublimation paper
  * A-SUB brand paper is also commonly recommended
  * Only one side is printable
  * You can trim the part you didn't use for later use

### Slate

### Coated aluminum


## Steps

### Image or text in SVG

(E.g. from Inkscape, beware hidden layers added by google sheets)

You can also use 2D sketching tools directly in rayforge for simple objects

### Connect via octoprint

* goto octopi.local, connect, home machine

### Test print

* (Optional) test print to intended settings

### Align workpiece

* Typically you need to reverse the image, especially if it has text
* In gimp, right click, Image::Transform::FlipHorizontally

### Frame

* Just in case

### Initiate

* Play button

### Wait even more

After the print is done, wait a moment for the air in the laser to clear.
