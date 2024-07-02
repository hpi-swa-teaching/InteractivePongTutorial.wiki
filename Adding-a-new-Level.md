Every Level is a subclass of IPTLevel, which is a testCase subclass. 
On Class side each level needs to have the following methods:
- asString which contains the name
- levelIndex 
- visibleCodePieces, a Dictionary that contains the methods that are visible in this level
- description, a String that is displayed in the ChapterView
- explanations, a dictionary of strings, that are displayed in the explanationBox in the Browser
On instance side are the tests for each of the methods in this level.

Each method needs to be initialized beforehand via an Asset in the AssetLoader. Only methods that are in IPTBall, IPTGame or IPTPlayer should be changed.

When adding a new method into the assets, do not forget to list the file in methodIndex.txt too!