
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
