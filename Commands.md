# Version

Prints the version info of PoeFilterX

Usage: `poefilterx [version|-v]`

# Help

Prints out more detailed info regarding various commands

Usage: `poefilterx help <command name>`

# Init

Invokes a simple wizard to bootstrap a template PoeFilterX NPM project. This is likely you're starting place!

Usage: `poefilterx init`

# Build

Compiles a Filter file from a .filterx file. If executed from within a directory with a single .filterx file present, path does not need to be provided

Usage: `poefilterx build [--p|--path <path>] [--o|--output <path>] [--var val]+`

* `[--p|--path ""path""]` - Path to the input .filterx file. If not specified will search for one in executing dir.
* `[--o|--output ""path""]` - Path to the output .filter file. Default: ""<sourceFileName>.filter""
* `[--v|--verbose true]` - Enables Verbose output, e.g. 'poefilterx build --v true'
* `[--VarName someValue]` - Any additional Environmental variables you wish to pass in to consume via %VarName% or etc. See: [[Code-Guide#variable-injection]]