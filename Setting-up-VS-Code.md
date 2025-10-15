***Table of contents***
- [Prerequisite](#prerequisite)
- [Cloning the repo & connect to GitHub](#cloning-the-repo-and-connect-to-github)
- [VS Code Extensions](#vs-code-extensions)
- [Update Git Configuration](#update-git-configuration)
- [Update VS Code User Settings](#update-vs-code-user-settings)
- [Configure Linting & Formatting](#configure-linting-and-formatting)
 - [ESLint](#eslint)
 - [Pylint & Black Formatter](#pylint-and-black-formatter)
- [Connect to extensions](#connect-to-extensions)
- [All done!](#all-done)

# Prerequisite
- VS Code, Python (e.g. 3.13), Git

Read [list of requirements](https://github.com/SOSANE/SosanesTemplateProject/wiki/List-of-requirements)


# Cloning the repo and connect to GitHub
## 1. With HTTPS
```sh
git clone https://github.com/SOSANE/SosanesTemplateProject.git
```
## 2. With SSH
Create key:
```sh
ssh-keygen -t ed25519 -C "your_email@example.com"
```
A new key has been generated

On GitHub, navigate to `Settings` > `SSH and GPG keys` > `New SSH key`

Add the content of `C:\Users\<username>\.ssh\id_ed25519.pub` in key input box

Clone project:
```sh
git clone git@github.com:SOSANE/SosanesTemplateProject.git
```


# VS Code Extensions
| Extension                                                                      | Author/Organisation |
| ------------------------------------------------------------------------------ | ------------------- |
| Python, Pylance, Python Debugger, Python Environments, Black Formatter, Pylint | Microsoft           |
| Container Tools, Dev Containers, Docker                                        | Microsoft           |
| ESLint                                                                         | Microsoft           |
| GitHub Actions                                                                 | GitHub              |
| Git Graph                                                                      | mhutchie            |
| Git History Diff                                                               | Hui Zhou            |
| GitLens — Git supercharged                                                     | GitKraken           |
| PostgreSQL                                                                     | Chris Kolkman       |
| Django                                                                         | Baptiste Darthenay  |
| Django-Intellisense                                                            | shamanu4            |
| Path Intellisense                                                              | Christian Kohler    |
| Tailwind Intellisense                                                          | Tailwind Labs       |
| Vitest                                                                         | Vitest              |
| YAML                                                                           | Red Hat             |
| Live Share                                                                     | Microsoft           |
| Prettier                                                                       | Prettier            |

# Update Git Configuration
Edit `C:\Users\<username>\.gitconfig` with
```ini
[core]
	editor = code --wait
[user]
	email = <Some email>
	username = <Some username>
[init]
	defaultBranch = main
[push]
	default = matching
[alias]
	up = pull --rebase
	st = status
	upd = remote update
	a = add .
	cm = commit
	create = "!git checkout -b $1 && git push origin -u $1;"
[gui]
	encoding = utf-8
```

# Update VS Code User Settings
Edit `C:\Users\<username>\AppData\Roaming\Code\User\settings.json`
```json
"workbench.secondarySideBar.defaultVisibility": "hidden",
"explorer.autoReveal": "focusNoScroll",
"git.autofetch": true,
"eslint.run": "onSave",
"eslint.trace.server": "off",
"editor.tabCompletion": "on",
"diffEditor.ignoreTrimWhitespace": false,
"workbench.editor.wrapTabs": true,
"python.defaultInterpreterPath": "C:/Users/<username>/AppData/Local/Programs/Python/Python313/python",
"python.analysis.autoImportCompletions": true,
"[python]": {  
"editor.defaultFormatter": "ms-python.black-formatter"
 },
"editor.formatOnType": true,
"[javascriptreact]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
"[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
"[jsonc]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
"[dockercompose]": {
    "editor.insertSpaces": true,
    "editor.tabSize": 2,
    "editor.autoIndent": "advanced",
    "editor.quickSuggestions": {
      "other": true,
      "comments": false,
      "strings": true
    },
    "editor.defaultFormatter": "redhat.vscode-yaml"
  },
  "[github-actions-workflow]": {
    "editor.defaultFormatter": "redhat.vscode-yaml"
  }
```


# Configure Linting & Formatting

## ESLint
Check if ESLint extension is working.

...


## Pylint and Black Formatter
Check if Pylint and Black formatter extensions are working.

...

To verify formatting for `*.py` files, use `black` formatter:
```sh
python -m black --check . # OR use 'black check .'
```

Run linter with:
```sh
python -m pylint $(git ls-files *.py) # OR use 'python -m pylint --recursive=yes backend'
```

# Connect to extensions
...

# All Done!
Next up -> [running the application](https://github.com/SOSANE/SosanesTemplateProject/wiki/Running-the-project)