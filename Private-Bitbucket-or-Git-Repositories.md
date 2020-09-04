1. give the deploy key access to the git repositories in your bitbucket
2. add ARG LAGOON_SSH_PRIVATE_KEY to your dockerfile (before the step of the build process that needs the ssh key)
3. add RUN /lagoon/entrypoints/05-ssh-key.sh to your dockerfile (before the step of the build process that needs the ssh key)


```RUN /lagoon/entrypoints/05-ssh-key.sh && composer install && rm /home/.ssh/key```