Add the `PathablePlatform` script to a platform you want the AI to be able to navigate.

This script will (on Awake, and on editor Update currently) find all platforms which and agent can reach using the specified parameters.

[[images/pathfinding_parameters.png]]
Parameter explanation:


`Agent Jump Height`  
The max height the player can jump
Affects the Blue Zone's height above the left and right edge points. Also affects how high to search for platforms above this one  


`Agent Jump Distance`  
The max lateral distance the player can jump
Affects the Blue Zone's width at it's top.


`Agent Float Distance`  
The distance the agent can move laterally per grid unit it drops.  
Affects the Blue Zone's rate of expansion


`Agent Drop Height`  
The maximum distance the agent should be allowed to drop.  
Affects the Blue Zone's height.


`Grid Unit`  
The number of world units each grid unit should be considered.
Large values will decrease accuracy, but increase performance in editor and on awake. Small values increase accuracy at the cost of performance.
**Note:** Because I programmed this is a rush, and suck, it also affects the width growth rate of the Blue Zone.


[[images/pathfinding.png]]

Blue Zone:  
Reachable by the agent when it jumps/falls/walks off the edge of the platform. (Roughly correct, vizualization math is a bit off)

Yellow Wire Spheres:  
Left and right edges of the path-able platform surface

Red Lines:  
Connects to other platforms which can be reached from this platform