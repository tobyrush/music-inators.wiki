### Syntax

    width = this.drawMusicSymbol(x, y, symbol, size, align, [color]);

### Parameters

`x` (pw units) The horizontal coordinate for the origin point the music symbol.

`y` (ph units) The vertical coordinate for the origin point of the music symbol.

`symbol` (string) The code for the music symbol, as indicated in the table below.

`size` (ph units) The vertical height of the music symbol.

`color` (string, optional) The color of the music symbol. This parameter is optional; if omitted, it defaults to black.

### Return value

This function does not provide a return value.

### Description

Draws the music symbol `symbol` at (`x`,`y`) with height `height`. An optional parameters allows specification of color.

The parameter can be any of the following:

  'flat'            a flat accidental symbol
  'natural'         a natural accidental symbol
  'sharp'           a sharp accidental symbol
  'doubleSharp'     a double sharp accidental symbol
  'doubleFlat'      a double flat accidental symbol
  'tripleSharp'     a triple sharp accidental symbol
  'tripleFlat'      a triple flat accidental symbol