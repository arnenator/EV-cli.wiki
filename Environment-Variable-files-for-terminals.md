This page here will document what and where environment variable files are both the global and user local.

# BASH

**Global**

`/etc/profile`

**User local**

`~/.bash_profile`

# ZSH

For reference to the below files, here is a source describing what they are for: https://unix.stackexchange.com/questions/71253/what-should-shouldnt-go-in-zshenv-zshrc-zlogin-zprofile-zlogout

**Global**

`/etc/zprofile`

**User local**

`~/.zshrc` <-- Is the one with all the `export` declarations
The above file is what is called a configuration file for ZSH shells. It is being loaded when you open the terminal.

`~/.zshenv` <-- Checkout what it is