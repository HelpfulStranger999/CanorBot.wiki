# The Configure Command

This command can only be used by users with the manage server permission.

## Roles

This sub command lists the roles on your server

### List

This is straightforward enough. By typing `/?configure roles list` the bot brings up a list of every role on the server along with its id.

### Get

__Requires parameter *name*__
This command searches for a role that has the specified name and displays the role's id.

## Settings

This command lists your current settings.

## Set

This command allows users to configure the settings for the server

__ Requires parameter *mod role id* __
__ Requires parameter *request streams role id* __
___ Optional parameter *user limit* ___ - *Default 10*
___ Optional parameter *queue limit* ___ - *Default 1048576* **MAX 1048576**

Mod role id and stream role id can be found using the roles sub command