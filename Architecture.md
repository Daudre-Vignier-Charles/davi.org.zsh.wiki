## zshrc

In ZZ, the `$HOME/.zshrc` file is not supposed to be modified except for the "configuration" section. This file has two purposes:

- Print the welcome message when opening an interactive shell

- Load the init files.

## login message

The connection message is a script: `$HOME/.zsh/login_msg.zsh`.

It can be changed easily, without worrying about its loading.

It can be disabled by setting the LOGIN_MSG variable to `false` in the "configuration" section of the zshrc.

## init files

The init files sourced by the zshrc are files located in the `$HOME/.zsh/zshrc.d` directory.
Each of them is responsible for performing a specific task.
The user can add init files as long as they respect the specifications that are essential.

### specifications

- files **must** start with three digits, the priority number.
- Any file that does not start with this priority number will not be loaded.
- The lowest priority number is 000, the largest is 999.
- The files will be executed in ascending numerical priority order from 000 to 999.
- files **must** have the extension **.init.zsh** otherwise they will not be loaded.
- files **must** have and underscore "_" between the priority number and the init file name.

The name of the script must be of the following form:

        555_myscript.init.zsh

        700_otherscript.init.zsh

Either the priority number, an underbar, a clear and explicit name and the extensions **.init.zsh**.

### basic init files 

 - 000_export.init.zsh

>generic export like `MANPAGER`, `EDITOR`, `GREP_COLOR`, `PATH`, etc.

 - 001_autoload.init.zsh

>autoload of builtin functions

 - 002_zmodload.init.zsh

>loading of zsh modules

 - 003_setopt.init.zsh

>set/unset zshell options

 - 005_history.init.zsh

>setting history system

 - 006_completions.init.zsh

>load completions

 - 007_style.init.zsh

>zstyle collection

 - 008_zle.init.zsh

>Init ZLE, set generic bindkey.

 - 800_sourcer.init.zsh

>Source user alias, user functions, and zz internal functions.

 - 850_update.init.zsh

>Automatic update can be disabled in the "configuration" section of the zshrc file.
>
>`AUTO_UPDATE=[true/false]`
>
>Synchronizing automatically with production can also be disabled separately.
>
>`UPDATE_AUTOSYNC=[true/false]`

 - 900_plugin.init.zsh

>Plugin loader.

 - 990_prompt.init.zsh

>Set prompt and prompt options. The prompt is for now a builtin zz and can not be changed. The simplest option to change prompt is to disable the init file by deleting for example its priority number and creating a new init file.

 - 995_cleaner.init.zsh

>Cleans the ZSH environment, some global variables and functions are internal to ZZ and are no longer useful once the shell is loaded. They are deleted in this file.
