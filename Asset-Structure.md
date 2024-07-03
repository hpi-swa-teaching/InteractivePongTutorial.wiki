All our CodePieces (The methods that are displayed in the Levels and can be changed) are loaded from files in the GitAssetLoader.
The structure of the files is:

method head

°°°°° "This separates the variants (CodePieces for different Levels)"

ChapterNumber

LevelIndex

°°

Initial code

°°

Solution code

°°°°° "Here a new variant begins"

ChapterNumber

LevelIndex

°°

Initial code

°°

Solution code

°°°°°

Dont forget to add you finished Assets to /assets/methodIndex.txt. A CodePiece for it will then be automatically created.
