# zPermissions setup
First of all make sure you have zPermissions configured to work with MySQL. To do so, [check this page](http://bukkit.gamepedia.com/Bukkit.yml#database). I do not provide support on this step. If you require assistance, contact zPermissions's developers.

Once you have setup zPerms to work with MySQL, please ensure that the database you're using is accessible from the computer bungeecord is running on.

Now, on to the actual configuration. Open _config.yml_ and set **permissionsSystem** to **ZPERMS**.
Add your MySQL connection details under **mysql:**.
Change **updateInterval** to the amount of minutes between automatic database updates.
Change **def-group** to the name of your default group.

If you change the default values on zPerms's config, edit the appropriate tables to match your changes.

Here's a complete config.yml setup to work with zPerms:
```yaml

# Choose your permissions system. (ALL UPPERCASE AS ON THE LEFT LIST)
# Supported systems:
# PEX - PermissionsEx
# SEXYPEX - SexyPex
# ZPERMS - zPermissions

permissionsSystem: ZPERMS

mysql:

  # MySQL Hostname
  hostname: localhost

  # MySQL Username
  user: root

  # MySQL Password
  pass: password

  # MySQL Database
  db: server

  # MySQL Port
  port: '3306'

# Minutes between updating/reloading permissions automatically
updateInterval: 120



# Optional settings for each permissions system. Only edit the settings under the permissions system you are using

# PermissionsEx settings
pex:
  tables:

    # PEX MySQL table names
    # If you didn't change the default values on pex's config for 'aliases' leave as it is
    permissions: permissions
    permissions_inheritance: permissions_inheritance


# SexyPex settings
sexypex:
  tables:

    # SEXYPEX MySQL table names
    # If you didn't change the default values on permissionsex's config for 'aliases' leave as it is
    permissions: permissions
    permissions_inheritance: permissions_inheritance

# zPerms settings
zperms:
  tables:

    # ZPERMS MySQL table names
    # If you didn't change the default values on permissionsex's config for 'aliases' leave as it is
    permissions: entries
    permissionsInheritance: inheritances
    memberships: memberships
    entities: entities
def-group: "MyDefaultGroup"
```