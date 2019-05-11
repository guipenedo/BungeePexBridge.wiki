# PermissionsEx setup
First of all make sure you have PermissionsEx configured to work with MySQL. To view how, [check this page](https://github.com/PEXPlugins/PermissionsEx/wiki/Plugin-Configuration#mysql-backend-configuration). I do not provide support on this step. If you require assistance, contact PermissionsEx's developers.

Once you have setup Pex to work with MySQL, please ensure that the database you're using is accessible from the computer bungeecord is running on.

Now, on to the actual configuration. Open _config.yml_ and set **permissionsSystem** to **PEX**.
Add your MySQL connection details under **mysql:**.
Change **updateInterval** to the amount of minutes between automatic database updates.

If you change the default values on pex's config for 'aliases', edit the following to match your changes:
**permissions** and **permissions_inheritance**.

Here's a complete config.yml setup to work with pex:
```yaml

# Choose your permissions system. (ALL UPPERCASE AS ON THE LEFT LIST)
# Supported systems:
# PEX - PermissionsEx
# SEXYPEX - SexyPex

permissionsSystem: PEX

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

## Common Issues
Make sure the table names are the actual table names PEX is using.

Sometimes there are issues due to unset/incorrectly set rank ladder. Try following the instructions [here and setup a default rank ladder](https://github.com/PEXPlugins/PermissionsEx/wiki/Ranks-(Promotion-and-Demotion)).