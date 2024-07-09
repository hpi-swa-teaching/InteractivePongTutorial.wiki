### Level 01: Initialize Player

- newly visible classes and methods:
	- Player *
		- initialize
		- readonly game getter/setter
	- Game 
		- initializePlayers (use center over position)
		- readonly player left/right getter setter
- Initial state:
	- getter/setter done already
	- rest is empty with comment -> maybe show how to init 1 player, maybe orient from initializeBall
- Explain/Task:
	- Initialize the Player with color, extent and speed 0.
	- initialize Player from Game: set center and addmorph for both players

### Level 02: Player Movement

- newly visible classes and methods:
	- Player
		- up / down / stop
		- readonly defaultSpeed
		- readonly speed getter/setter
		- step
		- move (rework complicated statement to clamp)
	- Game
		- readonly initializePlayer -> up
- Initial state:
	- default speed is constant
	- speed getter/setter given
	- initializePlayer sends players up
- Explain/Task:
	- set speed in up/down to default speed (negated) and to 0 in stop
	- move: calc and set new position and clamp to game height - player height
	- step: move with speed
	
### Level 03: Keyboard input

- newly visible classes and methods:
	- Game
		- (mouseEnter: / Leave:) leave out for now
		- keyUp: / Down:
		- handlesKeyboad:
- Initial state:
	- all empty
- Explain/Task:
	- keyDown: move respective player up/down depending on key
		- left with w/s, right with arrows
		- explain how to get the key e.g. \$W, \$S, Character arrowUp
		- ifTrue if not explained yet
	- keyUp: stop respective Player
		- use "or" or collection comparison like anySatisfy
		- ifTrue