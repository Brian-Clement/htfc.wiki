To sync files from the test environment, run the following command in your local environment:

```
drush rsync @SOURCE-ALIAS:%files @DESTINATION-ALIAS:%files
```

Or in this case:

```
drush rsync @htfcd8.test:%files @htfc.local:%files
```

For private files:

```
drush rsync @htfcd8.test:%private @htfc.local:%private
```