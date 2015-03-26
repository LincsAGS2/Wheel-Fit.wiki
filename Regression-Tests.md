**Enter Regression tests and corresponding task**
--------------------------------------------------------------------------------------------------------------
\<Adam\>
Regression test for endless game mode: 
* play through the game for more than 10 minutes.
* check collisions, level generation, object spawning etc run as intended.

Result = after a certain amount of time, usually around 10 minutes, it appears the current method of level generation causes the frame rate to drop too low and make the gaps between sections of level that are generating visible to the player.

Action = new level generation where by it generated a level at the beginning of the game in order to eliminate this issue.
--------------------------------------------------------------------------------------------------------------

\<Adam\>
Regression test for first person view:
* each time an object is edited or added to the scene run in play mode to ensure it is correctly visible and behaving as expected in first person mode

Result: outcome as expected, no action needed
--------------------------------------------------------------------------------------------------------------

\<Adam\>
test for level loading
* each time a new build is created play test the level to ensure the correct levels are loaded.

Result: outcome as expected - requires more merges
--------------------------------------------------------------------------------------------------------------

NPC / Obstacle / Powerup Spawners
Auto matic In editor Debug display

red lines display the spawn range of the spawners
Debug.log displays how many of each type has been spawned

Predicted result from spawners:
They spawn each type of spawn on a set time ( declared in the editor ), no NPC / Obstacle / Powerup  spawn outside of the displayed spawn zone, and none of them overlap