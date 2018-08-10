### Run only if Drupal not installed

```
tasks:
  post-rollout:
    - run:
        name: IF no Drupal installed drush si with no email sending
        command: |
            if [[ $(drush core-status bootstrap --pipe) == "" ]]; then
                #### whatever you like
            fi
        service: cli
        shell: bash
```