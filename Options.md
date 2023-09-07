This addon predicts where major waypoints around a race are based on when your character made the largest changes in direction. These options can tweak how the algorithm predicts and accepts where waypoints are:

Radius to Activate - this is how many yards away from a checkpoint you need to be during a new attempt at the race, for the addon to accept you have reached the checkpoint. A lower number will mean a more accurate timer, but can also mean a checkpoint gets missed if you fly a different path on your attempt.

The addon uses two methods to calculate waypoints. The first is based on points around the race with your biggest change in direction. The "fallback" is to simply divide the race up into six equal pieces based on time. The fallback is only used if the first method does not assign enough waypoints.

Minimum Checkpoints - if the first method assigns fewer checkpoints than this, the fallback method will be used instead

Maximum Checkpoints - if the first method assigns more checkpoints than this, the method will be tried again with a slightly larger change-of-angle requirement

Fallback Checkpoints - if the fallback method is used, this is how many pieces to divide the race up in to

Minimum Time Spacing - the minimum number of seconds between checkpoints for the first algorithm