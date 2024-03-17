# User Guides Section

## I want to...

* Create a Layout for a given size (example a poker card) - [see below](#what-should-my-layout-size-be)!
* Generate files for use with [The Game Crafter](https://www.thegamecrafter.com/): [CardMaker Game Crafter Guide](user-tgc)
* Export cards for use with [Tabletop Simulator](https://www.tabletopsimulator.com/) - See [Users Tabletop Simulator](user-tabletop-simulator)
* [Create cards with non-English characters](user-utf8)
* [Run CardMaker with Linux](user-linux)

## Tutorials

This section is a work in progress (your feedback helps!).

### The Basics

* [CardMaker Basics](user-basic)
* [Basic Deck](user-basic-deck)

### References

* [References Basic](user-references-basic)
* [References Defines](user-references-defines)
* [References Overrides](user-references-overrides)
* [References - Working without a Reference](user-references-without)
* [References - Data Referencing with Parameters](user-references-parameters)
* [References - Google](user-references-google)

### Elements

* [Elements - Definition Variables and Logic](user-elements-variables-logic)

#### FormattedText

* [FormattedText - Basic Font Manipulation](user-formattedtext-basic)
* [FormattedText - Inline Images](user-formattedtext-inline-images)

### Exporting
* [Exporting - PDF](user-export-pdf)

### Learning More

See the `Card_Maker.pdf` (manual) included with every [release](https://github.com/nhmkdev/cardmaker/releases) for much more information.

## What should my Layout size be?!

This is a common issue users face when creating a new layout.

Questions you need answers to before continuing:

1. What size of card / component do you want to make? (you'll need the value in inches)
2. What is the dots per inch (DPI) you are targeting?

If you do not know how to answer the second question I would strongly recommend you assume 300DPI.
This is a standard DPI that most printers should be able to output. If you plan to export to PDF
for sharing/printing 300DPI will also work fine and give you fine quality output.

### A bit of math

You will need to calculate the width and height based in the size and DPI.

Pixel width = (width of card in inches) x DPI

Pixel height = (height of card in inches) x DPI

#### Poker Card Example

Poker cards are 2.5" wide and 3.5" high.

So with a DPI of 300:

750 = 2.5 x 300

1050 = 3.5 x 300

Good Luck!