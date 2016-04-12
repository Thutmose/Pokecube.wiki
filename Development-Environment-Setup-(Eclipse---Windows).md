(Page in progress)

Here are instructions for setup of development environment for eclipse, in windows.

Step 1 - Download Git Repository: 
Clone the Pokecube Repository somewhere.  For this, I use the eclipse built-in Git manager.

The git repositories view in eclipse can be opened by clicking "Window", then "Show View", then "Other", or by pressing Alt-Shift-Q then Q

Once it is open, click Clone a Git repository, and paste "https://github.com/Thutmose/Pokecube.git" into the URI field, then press next, select the branches you want to work on, then press next again, and confirm that it is saving to where you want it, make note of where it saves to, that location will be refered to as the "Pokecube Directory" for the rest of this page.

Press finish to finish the clone, this might take a while, depending on your download speed.

Step 2 - Download and setup MinecraftForge development environment:
Due to a bug in forge, for running pokecube addons in eclipse development mode, the source must be in the buildpath, rather than using a compiled library jar, and a compiled library jar is needed to actually compile the addon.

For this reason, the forge development environment needs to be setup primarily for Core, and then have the source for the addon added as an external source folder.

To setup the development environment for core, download one of the MDK packs from http://files.minecraftforge.net/maven/net/minecraftforge/forge (which one generally does not matter), then extract it somewhere other than the Pokecube Directory.

From the MDK, move only gradlew.bat, the eclipse directory and the gradle directory into Pokecube Directory/Pokecube Core

Your contents of Pokecube Directory/Pokecube Core should look like this:
![](http://i.imgur.com/cp44jRE.png)

Then, either run the setuppokecubecore.bat in the Pokecube Directory, or, in command prompt opened in the Pokecube Directory/Pokecube Core directory, run "gradlew setupDecompWorkspace eclipse".

This should download and setup the forge development environment.