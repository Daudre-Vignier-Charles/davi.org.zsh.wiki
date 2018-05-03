## zshrc

In ZZ, the `$HOME/.zshrc` file is not supposed to be modified except for the "configuration" section. This file has two purposes:

- Print the welcome message when opening an interactive shell

- Load the init files.

## login message

The connection message is a script: `$HOME/.zsh/login_msg.zsh`.

It can be changed easily, without worrying about its loading.

![ico_settings](https://user-images.githubusercontent.com/17654421/39585350-e1ae86c0-4ef4-11e8-8765-761edeceaf95.png)It can be disabled by setting the LOGIN_MSG variable to `false` in the "configuration" section of the zshrc.

## init files

The init files sourced by the zshrc are files located in the `$HOME/.zsh/zshrc.d` directory.
Each of them is responsible for performing a specific task.
The user can add init files as long as they respect the specifications that are essential.

#### specifications

![ico_warning](https://user-images.githubusercontent.com/17654421/39585351-e1d9468a-4ef4-11e8-96ee-41571295f7f4.png)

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

#### usage

The init files are there to automate some tasks. For example, the user can create an alias or function without worrying about loading that alias or function. It is enough for the user to create the function or the alias in the appropriate folder (`$HOME/.zsh/resources/functions` or `$HOME/.zsh/resources/alias`), the init file `800_sourcer.init.zsh` will automatically source them.

Init files can be disabled very simply: just delete their priority number or extension. This is obviously very useful for debugging.

Add complex features is simple: you must add a new init file that will itself be sourced by the zshrc.

![ico_settings](https://user-images.githubusercontent.com/17654421/39585350-e1ae86c0-4ef4-11e8-8765-761edeceaf95.png)If the feature you want to add is only to source a large number of files, you can add the folder containing those files to the directory list of the `ZSOURCE_PATH` variable in the zshrc "configuration" section.

![ico_warning](https://user-images.githubusercontent.com/17654421/39585351-e1d9468a-4ef4-11e8-96ee-41571295f7f4.png)To source a file from the directories of `ZSOURCE_PATH`, the file **must** have the extension **.s.zsh**.

#### init file list

[[Go to this page]](init_list)