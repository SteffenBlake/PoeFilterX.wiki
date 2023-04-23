Installation has been designed to be as quick and painless as possible. Currently there are two options supported with plans to add additional in the future if there is demand for it.

# NPM Installer (AKA the easy Toucan Way, do this one)

Step 1: Ensure you have Node installed (you can check by executing `npm -v` in your terminal)  
https://nodejs.org/en

Step 2: Execute the following in your terminal: `npm install -g git+https://github.com/SteffenBlake/PoeFilterX-NPM`

Step 3: Thats it, you should now be able to check it works by execute `poefilterx version` to verify it has installed correctly

# Windows Installer (AKA the old way, don't do this anymore, but I will keep it around for legacy support)

Simply head over to the [[Latest Release|https://github.com/SteffenBlake/PoeFilterX/releases/latest]] page and download the respective `PoeFilterX.WindowsInstaller-<Version>.exe` executable.

Then run it as administrator, and everything should be bootstrapped and ready to go! You should now be able to open a fresh terminal and run the command `poefilterx version` to validate everything installed correctly.

If that doesnt work, **try a restart**, the poefilterx installation process modifies the windows PATH environment to register it as a terminal command and sometimes this modification requires a restart to take effect, depending on how your machine is setup.

If that still doesnt work, try opening up Powershell in Administrator mode and manually invoke the installer from its terminal, this should provide you hopefully with info on what is going wrong, and you can feel free to [[open a bug report|https://github.com/SteffenBlake/PoeFilterX/issues/new]] for the issue you are having!

# Standalone Installer (The really REALLY old way, you REALLY probably don't want to do this one either unless you know what you are doing)

If you wish to run PoeFilterX in standalone mode that works as well, but keep in mind this will not register it on PATH and will require you to manually invoke it's full path from the commandline.

Simply navigate to the [[Latest Release|https://github.com/SteffenBlake/PoeFilterX/releases/latest]] page and download the .zip file matching your architecture, the PoeFilterX executable will be contained within which can have arguments passed into it the same as usual.

# More to come, including..

* Linux Support (Work in Progress)
* Android Support (Work in Progress for anyone who likes Termux+Dex)
* Docker Image (for those who want to really make the process one click and run!)
* VS Code Plugin for code completion/intellisense and keybinding

# What to do next?

Why not check out the [[Your first project|Your-First-Project]] guide to learn the ropes?