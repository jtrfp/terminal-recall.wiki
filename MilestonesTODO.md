##Milestones and TODO
Given in order of top priority to least

###Reverse-Engineering Phase
  * Reasonable nVIDIA support for <4 years old
  * Load all official valid`*` TV/Fury3 BINs
  * ~~~Player starts at correct start point and orientation~~~
  * Map window
  * Player HUD/Status/Crosshairs
  * Integrate model scale into matrices to free up packed bits
  * Proper orientation of world objects
  * Correct player movement and controls
  * All objects have approximately correct AI
  * Projectiles
  * Collision detection with objects
  * Collision detection with ground
  * Collision detection with tunnel
  * Tunnels properly work, separate tunnel/terrain modes
  * ~~~Terrain looping~~~
  * Terrain mirroring mode
  * Sound
   * SFX
   * .MOD music
  * Gamepad support
  * Mission objectives
  * Multiple view support
  * Level playable start to finish
  * Levels load / clear GPU cleanly between levels
  * Save games (java bean format)
  * Welcome screen and music like in Fury3
  * Player setup dialogs
  * Game playable start to finish
  * Game is proof for file parsers
###Milestone: Game is playable but crude
  * Formalize low-level engine (big task)
   * Transfinite/Surreal numbers
   * Cumulative math
   * Functional-Reactive data structures
   * Procedural/Functional barriers
   * Dynamic allocation of GPU resources (no more global load/clear cycles)
    * Resizeable buffers
    * Dynamic texture palette tree (still power of 2 square)
  * Switch coordinates to 64-bit in java domain while maintaining 32-bit in GPU domain to eliminate Legacy->Proprietary conversion
  * Split GPU memory zones to Static, Dynamic and Stream
  * Formalize debug/log system
  * GUI for loading PODs
  * Save default pods to settings file
  * Loading screen
  * Briefing screens
  * Cutscenes
  * Backface removal in models
  * Improve loading time
  * Light sources
  * SVN-based installer/updater .JAR
   * JNLP?
###Milestone: Game is on-par to original
  * Auto-search for PODs
  * Load-and-cache .PODs during play
  * Integrate remakes from lllACRYONlll and Scott B
  * Integrate new SFX from lllACRYONlll
  * Support outside music for game w/ config screen
  * Algorithmic texture improvement
  * Volumetric clouds / Fog
  * Transparency-block parallax mapping, especially on terrain edges
  * Gloss mapping (integrated to texture improvement)
  * Water gloss and animation
  * Sound rendering engine
  * Extension system for 3rd party replacement models
   * BIN
   * 3ds?
  * Hack features
   * Override/Swap models Fury3-TV-MTMx-Hellbender
   * Physics modification
  * Aperture blur / Motion blur(?)
###Speculative
  * Spinoff standalone engine
   * Make available for use by MTMx project?
  * Hellbender support
  * Surround support
   * Surround music

`*` there may be some incomplete "lost" files and levels in the official game which could hypothetically be run but it is low-priority.