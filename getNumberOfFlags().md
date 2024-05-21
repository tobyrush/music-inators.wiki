### Syntax

    numberOfFlags = this.getNumberOfFlags(noteType);

### Parameters

`noteType` (string) The type of note in question. Possible values are `doubleWhole`, `doubleWholeSquare`, `eighth`, `half`, `halfStemless`, `oneHundredTwentyEighth`, `quarter`, `quarterStemless`, `sixteenth`, `sixtyFourth`, `thirtySecond`, `triangle`, `triangleStemless`, `whole`, `x`, and `xStemless`.

### Return value

`numberOfFlags` (number) The number of flags used to create the note indicated by `noteType`.

### Description

Returns the number of flags used to create the type of note given by `noteType`.