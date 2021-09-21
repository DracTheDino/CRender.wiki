Known bugs are listed here and low priority due to either being:

1) Low frequency - They don't happen often enough to warrant looking through the code base and fixing it.
2) Difficulty - If a bug is too difficult, it'll get put on the back-burner for easier and more productive bugs.
3) Not worth fixing - If the bug is small, unless someone decides to fix it themselves, odds are the bug will stay.
4) Being fixed - This means the bug is known and being fixed at some point soon.

## Currently Known Bugs

### Scaled loading bug

**Description:** When loading a scene, there is a small chance the scene will load at half it's height.

**State:** 1/2/3

**Cause:** Unknown.

**Fix:** Go into the instances tab, and change the vertical scale to 2 from 1.

### Restart finished render

**Description:** If you attempt to start a render that's finished, the application will freeze.

**State:** 2/3

**Cause:** Multi threading, locks and conditional variables are not setup properly to handle this situation.

**Fix:** None

### Texture-less Models don't appear in GPU draft mode

**Description:**  Models without textures will not appear in draft mode.

**State:** 4

**Cause:** The shader simply was not written with this in mind.

**Fix:** None - wait for hotfix.