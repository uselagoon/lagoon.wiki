### Run only if Drupal not installed

```
    - run:
        name: IF no Drupal installed
        command: |
            if tables=$(drush sqlq "show tables like 'node';") && [ -z "$tables" ]; then
                #### whatever you like
            fi
        service: cli
        shell: bash
```

### Different tasks based on Branch Name
```
    - run:
        name: Different tasks based on Branch Name
        command: |
          if [[ "$LAGOON_GIT_BRANCH" != "production" ]]; then
            ### Runs if current branch is not 'production'
          else
            ### Runs if current branch is 'production'
          fi
        service: cli
```

### Run shell script

```
    - run:
        name: Run Script
        command: './scripts/script.sh'
        service: cli
```

### Drupal & Drush 9: Sync Database & Files from master environment
```
    - run:
        name: Sync DB and Files from master if we are not on master
        command: |
          if [[ "$LAGOON_GIT_BRANCH" != "master" ]]; then
            # Only if we don't have a database yet
            if tables=$(drush sqlq 'show tables;') && [ -z "$tables" ]; then
                drush sql-sync @lagoon.master @self 
                drush rsync @lagoon.master:%files @self:%files -- --omit-dir-times --no-perms --no-group --no-owner --chmod=ugo=rwX
            fi
          fi
        service: cli
```