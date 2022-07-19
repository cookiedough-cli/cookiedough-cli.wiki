To properly define a flavor's root directory, you must define the following files defined [here](https://github.com/cookiedough-cli/cookiedough-cli/tree/main/.flavors/node)

- `flavor.json`
This file controls the prompter for the flavor itself when a user has chosen that flavor. It takes 3 string options:
```
"tag_name": "node",
"recipe_path": "/.flavors/node/",
"_copypath": "/.flavors/node/doughmap.json",
```
`tag_name` specifies the runtime id for the flavor, `recipe_path` defines the root dir for the files that configure it, so self referential in this case. `_copypath` defines where the `doughmap.json` lives which is our next files, it reflects the final property on the `flavor` file which is `doughmap`, aka the list of options for the prompt menu about the flavor.
- `doughmap.json`
As mentioned, `doughmap.json` reflects the `doughmap` property from the `flavor` file. The options selected by the user are read into the `doughmap.json` file and then mapped to the paths where the files are copied from during the writing phase of the program.