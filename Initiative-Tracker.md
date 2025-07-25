# Initiative Tracker
<img src="illustrations/tracker.png" width="400">

Column descriptions:
- The currently active character is highlighted.
- <img src="static/d20.svg" width="20"> - initiative column
- <img src="static/shield.svg" width="20"> - armor class column
- <img src="static/heart.svg" width="20"> - current HP column

You can enter simple arithmetic expressions in the HP column to ease calculations. They are evaluated once the cell loses focus.

![evaluation.png](illustrations/evaluation.png) -> ![img.png](illustrations/evaluation-complete.png)

Controls:
- Press <img src="static/forward.svg" width="20"> or <img src="static/back.svg" width="20"> to move to the next or previous character. You can also use `PageUp` and `PageDown`.
- Press <img src="static/save.svg" width="20"> to save the current encounter as an XML file.
- Press <img src="static/upload.svg" width="20"> to load an encounter from a file **_replacing the current one_**.
- Press **sort** to sort characters by initiative.
- Press **Add** to add a new character to the encounter.
- Press <img src="static/folder.svg" width="20"> to **_append_** a saved encounter to the current one.
- Use the dropdown list to set the HP display mode in the shared view.
- Press <img src="static/share.svg" width="20"> to open the shared access window.

## Shared Access
Press <img src="static/share.svg" width="20"> to open the shared tracker window

<img src="illustrations/shared-tracker-standard.png">

This is a pop-up widget to show the tracker to players. You can configure visibility of each column.

## HP Display Modes
In the shared view window, HP can be displayed as:
- Numeric (classic)
- Text status (Good / Injured / Dead)
- Progress bar