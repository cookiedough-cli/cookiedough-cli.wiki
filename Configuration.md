# Cookiedough Configuration

## Configuration Files

You can configure a `cookiedough.json` file in the directory you wish to run cookiedough to define workspace "crumbs" (settings), or define a `.cookiedough` file in your home directory to set global "crumbs". You can also define inline options that map roughly to the JSON options, which are defined [here](https://github.com/cookiedough-cli/cookiedough-cli/blob/main/packages/cookiedough-types/src/crumbs.ts#L19)

The priority for crumb resolution / merging will be the following order:

1. Highest Priority - inline
2. Default Priority - workspace
3. Lazy Priority - global

What this means is that global crumbs will be overridden by workspace ones, which will be overridden by inline ones. If none are supplied in any of these 3, the defaults will be loaded in at runtime.

## [`Default Crumbs`](https://github.com/cookiedough-cli/cookiedough-cli/blob/main/.env/.defaults.json)

### `path` options
Key | Description | Default Value |
----|--------|--------|
`path.allow_cwd_out` | determines whether or not the process is allowed to write to the `.` base directory of the process.| true
`path.custom_flavors` | array of strings containing the local/remote paths to custom flavor definitions. | null
`path.out` | directory to write project to | '.'
`path.parent_config` | config from which to extend settings | null

### `process` options
Key | Description | Default Value |
----|--------|--------|
`process.add_files_from` | local path to clone file tree from after writing a given flavor project, it can be used to override or add files from the base generation.| null
`process.always_use_prompt`| prompts for options which are already defined from a resolved local config | true
`process.default_flavor` | if `always_use_prompt` is false, this will take a default flavor used to skip the initial configuration menu into the next prompt menu for that flavor presets. | null
`process.detached` | run the process detached from the terminal that it was called from. | false
`process.disable_color` | run without using ansi color escapes | false
`process.dry` | run without output, just print the would-be output | false
`process.overwrite_existing_out` | if `true`, allows the process to overwrite any directory files that were in the `out` dir | false
`process.shell_prefix` | any shell commands run can be prefixed with this option | null

### `log` options
Key | Description | Default Value |
----|--------|--------|
`log.level` | log level | 'base'
`log.path` | path to write tmp files to | '.cookielog'
`log.write_logs` | boolean controlling fs logger | false

### `repository` options
Key | Description | Default Value |
----|--------|--------|
`repository.init` | initialize local repository in output directory | false
`repository.template_url` | url to a json file that defines the repo template structure to clone | null
