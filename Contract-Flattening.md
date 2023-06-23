# Contract Flattening

dream-flat produces a flattened version of the codebase.

# Features
- Code flattening
- Support multiple strategies

# Usage
`dream-flat` [target.sol | target.zip | directory]

`--contract` ContractName: Be sure to use that option when passing a zip or directory as input.

`--path` [export_library_root_path] : Enter the path to the top-level directory where the libraries are located, Options for receiving input as files only

The original slither-flat function didn't support zipfiles and directories, so we fixed that.

Strategies
dream-flat contains three strategies that can be specified with the --strategy flag:

`MostDerived`: Export all the most derived contracts (every file is standalone)

`OneFile`: Export all the contracts in one standalone file

Default: `MostDerived`