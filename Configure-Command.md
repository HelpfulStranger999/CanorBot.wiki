# The Configure Command

This command can only be used by users with the manage server permission.

## Roles

This sub command lists the roles on your server

### List

This is straightforward enough. By typing `/?configure roles list` the bot brings up a list of every role on the server along with its id.

### Get

**Requires parameter *name* **
This command searches for a role that has the specified name and displays the role's id.

## Settings

This command lists your current settings.

## Set

This command allows users to configure the settings for the server

** Requires parameter *mod role id* **
** Requires parameter *request streams role id* **
*** Optional parameter *user limit* *** - *Default 10*
*** Optional parameter *queue limit* *** - *Default 1048576* **MAX 1048576**

Mod role id and stream role id can be found using the roles sub command