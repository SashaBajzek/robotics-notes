11/30/2026

# Pick and place policy improvements

## Policy:

This is a follow up policy created to see if it could improve the accuracy of the first version referenced in the 11/3/26 and 11/19/26 notes.

The xlerobot's right arm starts at "home" position folded up, reaches out towards the table while opening its gripper, picks up a block about 4 inches, moves towards the X piece of tape, lowers the block until it's resting on the X, releases the gripper, then moves the arm back to "home" position while closing the gripper, and it remains there until the policy times out.  I had 5 different starting places for the block denoted by a piece of tape.


## Result:

The new policy is much more accurate.

There were 20 runs, with positions 1-5 each used 4 times, 30s each run.
The square block was used, positioned relative to the robot: straight (0°) for runs 1–5, turned ~10° clockwise for 6–10, ~10° counterclockwise for 11–20.

| | 11-10 Baseline | 11-29 New policy |
|---|---|---|
| Grasped | 1/20 | 19/20 |
| Grasped on first try | 0/20 | 18/20 |
| Placed | 0/20 | 19/20 |

[![Run 6, position 1, block turned about 10° clockwise. Video still: the robot's right arm reaching down to grasp the green block beside the X. Select to play the 12-second clip of it picking up the block and lowering it onto the X.](media/2026-11-29-eval.jpg)](media/2026-11-29-eval.mp4)


## What was different for this policy:

Multiple improvements were made to try to improve accuracy:
- The positions and target X were moved so that all are visible from the right arm wrist camera while the robot is in the home position.
- The number of training data episodes was increased from 20 to 50. The 60k checkpoint was used instead of the 20k checkpoint this time since there was more training data in order to have the same number of passes over the data.
- In the original policy, the block was allowed to rotate on top of the position marker freely up to about 45 degrees. In the new policy, it was limited from -20 to +20 degrees.
- The left arm was removed from the recorded data and policy since it was not participating.
- The standard deviation floor was dropped. It was used in the previous policy's rollout because it had the frozen left arm in the dataset. But since the left arm was removed, the rest of the standard deviations were well above 1 (smallest was 5.3), so it was not needed.
- After dropping off the block and returning home, the robot was held in the home position for 2-3 seconds before ending the recording.
- The rollout was chunked (no ensembling), same as the baseline.

## The misses:

- Run 10 counts as placed, but the block landed turned, with about 3 mm of the X still visible.
- Run 14 (position 4, block turned about 10° counterclockwise) is the only failure. The first grasp was at the right distance but to the right of the block. It pushed the block off the marker, then missed twice more before time ran out.
- Run 15 (position 5, also counterclockwise) succeeded on the third try. It twitched about 5 s in and pushed the block off the marker.
- Both runs 14 and 15 with errors came during the counterclockwise half of the runs, but runs 19–20 repeated the same counterclockwise setups and passed, so this is likely normal variation.

## Limits:

It's hard to say which changes exactly created the more accurate policy since so many things changed at once. The 50 demonstrations were recorded earlier the same day (11/29), and the 20 evaluation runs were done in one afternoon, with the same person placing the block every time. Each position was tried only 4 times, and each combination of position and turn only once or twice. Runs 16–20 were after sunset under room light; they all passed, but that's 5 runs.