##Key
I = Integer
B = Boolean 'true' or 'false' (no quotes)

### -Dorg.jtrfp.trcl.flow.Mission.skipNavs=I
Discard N NAV entries at start, not including START. Good for debugging boss. Note that this will not properly set chamber or boss states.

###-Dorg.jtrfp.trcl.startX=N   "".startY=N, "".startZ=I
Overrides start point for player. N coordinate is in modern units.

###-Dorg.jtrfp.trcl.godMode=B
B is true or false, case-insensitive.
Player is permanently indestructible.