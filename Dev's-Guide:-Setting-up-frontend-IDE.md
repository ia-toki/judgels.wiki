This sections explains how to set up IDE for local frontend development.

- [Prerequisites](#prerequisites)
- [Setting up VS Code project](#setting-up-vs-code-project)

## Prerequisites

Any IDE, but we highly recommend using VS Code. This section will only cover setup on VS Code.

## Setting up VS Code project

1. Open VS Code.
1. Open `judgels-client` directory. The project should now be ready.
1. Install [EditorConfig](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig) and [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) extensions.
1. Open Settings, then open the `settings.json`, and add the following config:

       "[javascript]": {
         "editor.tabSize": 2,
         "editor.defaultFormatter": "esbenp.prettier-vscode"
       },
       "[javascriptreact]": {
         "editor.tabSize": 2,
         "editor.defaultFormatter": "esbenp.prettier-vscode"
       },
       "editor.formatOnSave": true,

1. You're done!
