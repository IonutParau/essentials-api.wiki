Essentials has some built-in assistance functions to help you, but are not Essentials-only. Some of these are used internally by Essentials.
Those are:

# table.contains

Which will tell you if a table contains a element.

# V

Which will get a value and some parameters. If the value was a function, it would return what the function returned with those other parameters. If the value isn't a function, it returns the value.

# DoTrash

Since the game is based on Modchine, there is DoBaseTrash and DoBaseEnemy. But DoBaseTrash is quite limiting, and thus, there is DoTrash.

# :push(), :pull(), :grasp(), etc.

These are functions that can be called on cells. If a cell is set with `SetCell()` or is obtained using `GetCell()`, it will have it.
These will be called at their positions, which can also remove a few bugs that can occur with portals if the mods instead used something like BirdAPI.
There is also `:pos()`, which gets the position. These use a common key to get the position, so if you `table.copy()` the cell and set it somewhere else, the original also gets affected.

# FixCell
Gives the cell the good properties and position stuff.