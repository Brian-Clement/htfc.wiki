# Initial attempt (failing)
`drush sql-sync @htfc.local @htfcd8.dev`

Returned error:
```
 [error]  The command could not be executed successfully (returned: Warning: Permanently added 'htfcd8fnvwbfx6zr.ssh.devcloud.acquia-sites.com,34.200.237.33' (RSA) to the list of known hosts.
env: ‘drush9’: No such file or directory
, code: 0)
 [error]  Error: no database record could be found for target @htfcd8.dev
```

# Mild success

The error above was the result of Acquia's lack of support for Drush 9.  The ultimate fix will be to add a `policy.drush.inc` file overwriting the `%drush-script` variable, but for now I just added this to `htfcd8.aliases.drushrc.php`.  See https://github.com/acquia/blt/issues/856 for more details on this.

Syncing the databases required:

1. Ensure the site is configured on Acquia (database added, code checked out)
1. Run the following Drush commands: 
   - `drush @htfcd8.dev sql-drop`
   - `drush sql-sync @htfc.local @htfcd8.dev`

This syncs the local database up to the dev site in Acquia cloud.  Ultimately we'll want databases to move in the other direction, but for now this will suffice.

# Sync from Test environment to local

```
drush sql-sync @htfcd8.test @htfc.local
```

Be sure if you are syncing from remote to local that you reimport local config.

```
drush cim -y
```