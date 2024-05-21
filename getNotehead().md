### Syntax

    notehead = this.getNotehead(noteType);

### Parameters

`noteType` (string) The type of note in question. Possible values are `doubleWhole`, `doubleWholeSquare`, `eighth`, `half`, `halfStemless`, `oneHundredTwentyEighth`, `quarter`, `quarterStemless`, `sixteenth`, `sixtyFourth`, `thirtySecond`, `triangle`, `triangleStemless`, `whole`, `x`, and `xStemless`.

### Return value

`notehead` (string) The type of notehead associated with the given `noteType`. Possible values are `black`, `doubleWhole`, `doubleWholeSquare`, `half`, `triangle`, `whole`, and `x`.

### Description

Returns the type of notehead used to create the type of note given by `noteType`.