All `CodePieces` (The methods that are displayed in the Levels and can be changed) are loaded from files in the GitAssetLoader.


## CodeVariant
For each method in the game, you define multiple `CodeVariant`s.

It contains:
- `initialCode`: The code that is displayed at the beginning of the level. When hitting the Reset button, the user code will be replaced with this code
- `solutionCode`: This acts as a guide if the user is stuck and presses the Show Solution button. The user code is not assessed by this. For user code assessment, refer to [Adding a new Level](Adding-a-new-Level).

For each `CodeVariant` you define from with level onwards it is used. If a 'newer' `CodeVariant` exists for a game method, this is used instead.


## Defining CodeVariants

The separator for this file format is `°` (the degrees symbol).

The structure of the files is as follows.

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
