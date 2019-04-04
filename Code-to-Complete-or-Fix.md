## Files with nothing obviously requiring fixing/completion
* discovercontroller.vb
* endinggamecontroller.vb
* gamestate.vb
* aihardplayer.vb
* aimediumplayer.vb
* aioption.vb
* aiplayer.vb
* attackresult.vb
* battleshipsgame.vb
* direction.vb
* iseagrid.vb
* player.vb
* resultofattack.vb
* seagridadapter.vb
* tileview.vb
* ship.vb
* shipname.vb
* tile.vb

## Files needing completion/fixing
* deploymentcontroller.vb
Contains seemingly functional code that has been commented out. This is possibly leftover from a change of object name.

* gamecontroller.vb
Some lines related to a human handler have been commented out. It appears the human object in these instances may have been changed to a player object. However, the human object is referenced later, so it's unclear which is correct, or if they are meant serve separate purposes.

* gamelogic.vb
One commented instruction has only been partially implented

* gameresources.vb
Some lines have been commented out. They look similar to surrounding lines, and are mostly calls of DrawText with different parameters than their neighbours.

* highscorecontroller.vb
One possible flag in ReadHighScore - however, this could also be documentation that is poorly-worded

* menucontroller.vb
Some commented-out code similar to gameresources.vb. All these lines are call of DrawText writing out menu text.

* utilityfunctions.vb
DrawCustomField has one commented-out line and one flag.

* seagrid.vb
HitTile contains an if-then-else statement that is both incorrectly structured and incomplete. There is also a to-do comment in AddShip

