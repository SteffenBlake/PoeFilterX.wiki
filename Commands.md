# Version

Prints the version info of PoeFilterX

Usage: `poefilterx [version|-v]`

# Help

Prints out more detailed info regarding various commands

Usage: `poefilterx help <command name>`

# Update
Updates PoeFilterX, defaults to fetching latest version but can specify one to set to.

Also supports pulling forks of PoeFilterX from alternative authors/repos

Take extreme caution when updating from someone else's repo. 

Just because the executable is named PoeFilterX does NOT necessarily mean it's a legit version of the program. 

Usage: `poefilterx update [--v/--version x.x.x] [--p/--platform xxxxx]`

* `[--v|--version ""version""]` - Specific release ver to update/downgrade to. Defaults to 'latest'
* `[--p|--platform ""platform""]` - Executable Platform to pull. Defaults to win-x64
* `!!! [--a|--author ""name""]` - Github Repo Owner to pull from. Defaults to 'SteffenBlake (Me!)'
* `!!! [--r|--repo ""name""]` - Github Repo Name to pull from. Defaults to 'PoeFilterX'

# Build

Compiles a Filter file from a .filterx file. If executed from within 

a directory with a single .filterx file present, path does not need to be provided

Usage: `poefilterx build [--p|--path <path>] [--o|--output <path>] [--var val]+`

* `[--p|--path ""path""]` - Path to the input .filterx file. If not specified will search for one in executing dir.
* `[--o|--output ""path""]` - Path to the output .filter file. Default: ""<sourceFileName>.filter""
* `[--v|--verbose true]` - Enables Verbose output, e.g. 'poefilterx build --v true'
* `[--VarName someValue]` - Any additional Environmental variables you wish to pass in to consume via %VarName% or etc. See: [[Code-Guide#variable-injection]]