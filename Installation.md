The easiest way to get started is with the PoeFilterX extension for VS Code. You can also install the command line tool or download a standalone executable.

# VS Code Extension

Step 1: Open the Extensions view in VS Code and search for `PoeFilterX`.

Step 2: Install the PoeFilterX extension published by `SteffenBlake`.

Step 3: Open the Command Palette and run **PoeFilterX: Initialize Project** to create your first project.

You can also install the extension from a release file. Download the `.vsix` matching your operating system and architecture from the [[Latest Release|https://github.com/SteffenBlake/PoeFilterX/releases/latest]], then select **Install from VSIX...** from the Extensions view's menu.

# Command Line Tool

Step 1: Install the .NET 11 SDK.

Step 2: Open your terminal and run `dotnet tool install --global PoeFilterX`.

Step 3: Run `poefilterx --version` to check your installation.

To update the tool later, run `dotnet tool update --global PoeFilterX`.

# Standalone Executable

Head over to the [[Latest Release|https://github.com/SteffenBlake/PoeFilterX/releases/latest]] and download the archive matching your operating system and architecture.

Windows downloads use `.zip`; Linux and macOS downloads use `.tar.gz`.

Extract the archive, then run the included `PoeFilterX` executable from your terminal. On Windows the filename is `PoeFilterX.exe`.

Pass commands and arguments to it just like the installed tool, for example `./PoeFilterX --version`.

# Supported Platforms

The VS Code extension and standalone executable are packaged for Windows, Linux, Alpine Linux, and macOS, with x64 and ARM64 downloads for each.

# What to do next?

Why not check out the [[Your first project|Your-First-Project]] guide to learn the ropes?
