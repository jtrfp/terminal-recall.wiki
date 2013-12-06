##How to run the pre-built alpha-test versions of Terminal Recall

    Obtain one of the test .zips from the Downloads section
    Unzip it to your your local drive; be sure to maintain the directory structure therein when unzipping.
    In the unzipped directory there should be a .jar file named RunMe or something like it.
    Figure out the locations of your Fury3/TV POD files. For Fury3, you need both FURY3.POD and STARTUP.POD.
    Execute: java -jar RunMe.jar [path to FURY3.POD, TV.POD, or CDROM.POD] [path to STARTUP.POD] [levelName.LVL] 

If you get a 'permission denied' error in linux, execute chmod +x RunMe.jar

The order of the PODs isn't important but the LVL must be the last argument. The name of the LVL to run from the POD files is generally all caps with no directory markings on it.

To log: java -jar RunMe.jar ???.POD STARTUP.POD ???.LVL 1>std.log 2>err.log

Oddities, lags, and debug messages should be expected as this is still early in development. However, if you are getting crashes, showstops, or anything particularly bad please file a bug.

When filing a bug for a crash or failure to run, please copy/paste the resulting terminal (text from command line) output to the bug. This is immensely helpful.

TRCL restarts the JVM with its own settings by default. If you wish to manually set any JVM flags, add -Dcom.ritolaaudio.bypassConfigure=true to override TRCL's auto-configuration of the JVM.

**WARNING: This software is experimental; it runs in the JVM but makes native calls to GPU hardware. Although efforts are made to make the code as safe as reasonably possible, it is advisable to save your work and close running apps until confident your machine won't hard-crash. **