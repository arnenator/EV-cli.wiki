This page here will document what and where environment variable files are both the global and user local.

# BASH

**Global**

`/etc/profile`

**User local**

`~/.bash_profile`

# ZSH

**Global**

`/etc/zprofile`

**User local**

`~/.zshrc` <-- Is the one with all the `export` declarations
The above file is what is called a configuration file for ZSH shells. It is being loaded when you open the terminal.

`~/.zshenv` <-- Checkout what it is