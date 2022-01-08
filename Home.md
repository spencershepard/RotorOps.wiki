Welcome to the RotorOps wiki!

# Mission Editor code snippets
Add these to your waypoint actions.

## Troop Drops
### Drop troops from AI planes, helicopters, or ground vehicles. 
Copy and paste this into a Run Script command (advanced waypoint actions) to drop 8 troops from a ground vehicle or aircraft. Works with both friendly and enemy craft.
`local this_group = ...
RotorOps.deployTroops(8, this_group)`