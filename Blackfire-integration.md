To enable Blackfire support you first need to install the blackfire probe in the `php` image.
Add blackfire environment variables, easiest if you add them to the already existing `x-environment` key in `docker-compose.yml` like this:

```
x-environment:
  &default-environment
    [...] # leave existing environment variables
    BLACKFIRE_ENABLED: "true"
    BLACKFIRE_SERVER_ID: "blackfire-server-id" # from https://blackfire.io/my/settings/credentials
    BLACKFIRE_SERVER_TOKEN: "blackfire-server-token" # from https://blackfire.io/my/settings/credentials
```

Then you'll also need to add the blackfire service to your `docker-compose.yml`

```
  blackfire:
    image: blackfire/blackfire
    labels:
      lagoon.type: none
    environment:
      << : *default-environment # loads the defined environment variables from the top
```

then run `docker-compose up -d` and you should be able to run profiling via blackfire.
