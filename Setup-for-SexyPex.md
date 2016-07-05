# SexyPex setup
First of all make sure you have SexyPex installed on your spigot/bungee servers. To view how, [check this page](https://www.spigotmc.org/resources/sexypex-network-wide-ranks-with-pex.6512/). I do not provide support on this step. If you require assistance, contact SexyPex's developer.

Once you have setup SexyPex, please ensure that the database you're using is accessible from the computer bungeecord is running on.

Player groups and permissions are fetched from the database but **you need to specify group permissions on bungeecord's _config.yml_** (using the default permissions system). For example, if user testsubject is in group testgroup (on sexypex's database) then his permissions are fetched from permissions: testgroup: on bungee's config.yml. Please note that the default group is always called "default".


Now, on to the actual configuration. Open _config.yml_ and set **permissionsSystem** to **SEXYPEX**.
Add your MySQL connection details under **mysql:**.
Change **updateInterval** to the amount of minutes between automatic database updates.

If you change the default values on pex's config for 'aliases', edit the following to match your changes:
**sexypex: tables: permissions** and **sexypex: tables: permissions_inheritance**.

Here's a complete config.yml setup to work with sexypex:
```yaml

# Choose your permissions system. (ALL UPPERCASE AS ON THE LEFT LIST)
# Supported systems:
# PEX - PermissionsEx
# SEXYPEX - SexyPex

permissionsSystem: SEXYPEX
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
```