##How to run the pre-built alpha-test versions of Terminal Recall

* Obtain one of the test .zips from the Downloads section
* Unzip it to your your local drive; be sure to maintain the directory structure therein when unzipping.
* In the unzipped directory there should be a .jar file named RunMe or something like it.
* Figure out the locations of your Fury3/TV POD files. For Fury3, you need both FURY3.POD and STARTUP.POD.
* Execute: java -Dorg.jtrfp.trcl.flow.Game.skipToLevel=[levelFile].LVL -jar RunMe.jar [path to STARTUP.POD] [path to additional .POD] [...]

Example: java -Dorg.jtrfp.trcl.flow.Game.skipToLevel=EGYPT.LVL -jar RunMe.jar "/home/chuck/pods/STARTUP.POD" "/home/chuck/pods/FURY3.POD"
... to play the first level of Sebek.

java -jar RunMe.jar "/home/chuck/pods/STARTUP.POD" "/home/chuck/pods/FURY3.POD"
... to play Fury3 from the beginning.

If you get a 'permission denied' error in linux, execute chmod +x RunMe.jar

The order of the PODs isn't important. If using FURY3.POD or TV.POD you need not specify the 'skipToLevel' property as it should figure it out automatically and start at the beginning but you can specify it if you'd like to skip anyway. The name of the LVL to run from the POD files is generally all caps with no directory markings on it.

Output will automatically print to log.html in the home directory of RunMe.jar. Stdout is black text, stderr is red text.

Oddities, lags, and debug messages should be expected as this is still early in development. However, if you are getting crashes, showstops, or anything particularly bad please file a bug.

When filing a bug for a crash or failure to run, please copy/paste the resulting log.html output to the bug. This is helpful.

TRCL restarts the JVM with its own settings by default to override the default settings. If you wish to enforce your JVM's default settings, add -Dorg.jtrfp.trcl.bypassConfigure=true to override TRCL's auto-configuration of the JVM.

**WARNING: This software is experimental; it runs in the JVM but makes native calls to GPU hardware. Although efforts are made to make the code as safe as reasonably possible, it is advisable to save your work and close running apps until confident your machine won't hard-crash. **