## Creating a PitGame
A PitGame must be created before it can be played. In order to create a PitGame, run the following command:

`/pigstop editor create <gamename> [inventorysize]`

The [inventorysize] is optional and must be a multiple of 9, and lower than 55.

## PitGame Editing
PitGames can be edited after their creation. Use tab completion after typing `/pigstop editor set <setting> <pitgame> <value>` to view available settings and values.

## PitGame Modifiers
PitGames have modifiers which alter how the PitGame works. Use tab completion after typing `/pigstop editor set modifiers <pitgame> <+/-> <modifier>` to view available modifiers.

Replace <+/-> with a `+` or a `-` for whether you want to add the modifier or remove it.

Modifiers for each PitGame can be viewed by running `/pigstop editor list modifiers <pitgame>`