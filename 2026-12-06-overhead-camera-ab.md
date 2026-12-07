12/06/2026

# Does an overhead camera help find the block?

## Policy:

This experiment was created to see if an overhead camera improves the accuracy of a pick and place policy when the block is outside of the wrist camera's view when the robot arm is in the starting position.

The xlerobot's right arm starts at "home" position folded up, reaches out towards the table while opening its gripper, picks up a block about 4 inches, moves towards the X piece of tape, lowers the block until it's resting on the X, releases the gripper, then moves the arm back to "home" position while closing the gripper, and it remains there until the policy times out.

I had 6 different starting places for the block denoted by a piece of tape.  Positions 1-3 and the drop off X position were in view of the wrist camera while the camera is in the home position and positions 6-8 were out of view of the wrist camera when in the home position.  The out of view positions were chosen making sure the shadows of the blocks were also out of view from the home position.  All positions are in view of the overhead camera.

(Positions 4 and 5 are left over from an earlier experiment and are not used in this experiment. The left arm is excluded from recordings and the policy as well.)


## Demo recordings and policy creation:

60 episodes were recorded to be used as training data, 10 recordings at each of the 6 positions, cycling through each position to get an even spread of lighting and human leader accuracy.  For each position, the block sat straight 4 times, turned 20° clockwise 3 times, and turned 20° counterclockwise 3 times.

A RealSense D435if camera was used for the overhead camera.  Unfortunately, LeRobot is only set up to record depth data and can't use it to train policies, so even though depth data was recorded, only the RGB data was used to train the policy.

The demos were recorded from late afternoon into dusk. The Amaran 200x light was on from the third of five batches of 12 recordings at full intensity pointed at the ceiling.

A black foam board was added at the edge of the mat furthest from the robot to block out the background and keep everything consistent for the overhead camera.

Two policies were created from the same 60 demo recordings: 1 that excluded the overhead camera and 1 that included it, both trained for the same number of steps (60K).  This ensures that both policies see the same demo data, so the only difference is adding the overhead camera data.

![Overhead view of the table from just behind the overhead camera.  View shows the black backdrop, the 1-3 position markers and dropoff X on the right side, and the 6-8 position markers on the left](media/2026-12-06-setup.jpg)

## Gripper breakage:

During the wrist-only policy's run 9, the gripper snapped.  Inspection showed that it sheared off in the direction of stress which happened to also be parallel to the 3D print layers.

The part was reprinted with the print layers perpendicular to the shear stress lines.

A calibration check showed that the new gripper was within 2 degrees of the same orientation, so new calibration was not needed (if it was off by a servo spline tooth, it would be roughly 15 degrees off).

The evaluation runs were restarted to run 1 for consistency.

![Two black 3D-printed gripper jaws side by side: the broken one on the left and the new reprint on the right. The TPU gripper pads were removed for this photo.](media/2026-12-06-gripper-jaw-broken-and-replacement.jpg)

## Result:

24 runs per policy, four passes through positions 1, 2, 3, 6, 7, 8, one rotation per pass: straight, 20° clockwise, 20° counterclockwise, straight again, in the same order for every policy.

| | Wrist camera only (day) | Wrist camera only (night) | Overhead + wrist camera (dusk) |
|---|---|---|---|
| Placed | 18/24 | 21/24 | 24/24 |
| First-try grasp | 15/24 | 16/24 | 24/24 |
| Wrist camera can see block (1–3) first try | 9/12 | 11/12 | 12/12 |
| Wrist camera can't see block (6–8) first try | 6/12 | 5/12 | 12/12 |
| Position 6 first try | 0/4 | 0/4 | 4/4 |

[![Robot reaches towards position 6 and successfully picks up the block using the overhead policy. Select to play the 17-second clip.](media/2026-12-06-overhead-position6.jpg)](media/2026-12-06-overhead-position6.mp4)

The wrist only data evaluations were done twice:  during the day and during the night to see if different lighting affects accuracy since the data the policy trained on was taken from late afternoon into dusk.  It did not have a significant change.  The policy struggled most when the block was placed at position 6.

The overhead eval ran at almost the same time of day as the demos; the wrist-only policy scored about the same in brighter and darker light, so light is unlikely to explain the gap, but the wrist-only policy was not tested in the exact same light.

Significant change occurred when the overhead camera policy was used.  It successfully picked and placed every eval run on the first try.

In conclusion, when the wrist camera can see the block from the starting position, the two policies did about equally well.  When it could not, the overhead policy grasped on the first try 12/12 and the wrist-only policy 6/12 times in daylight and 5/12 times at night, which shows that the overhead camera does improve accuracy.