### Run only if Drupal not installed

```
    - run:
        name: IF no Drupal installed drush si with no email sending
        command: |
            if ! drush status --fields=bootstrap | grep -q "Successful"; then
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