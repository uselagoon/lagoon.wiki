Create a file `location_append.conf`

```
location = /core/modules/statistics/statistics.php {
      try_files /dev/null @php;
}
```
In your `nginx.dockerfile` add the configuration file as a helper as a location_append (see https://github.com/amazeeio/lagoon/blob/master/images/nginx-drupal/drupal.conf#L57):

```
COPY .nginx-conf/statistics-passthru.conf /etc/nginx/conf.d/drupal/server_append_statistics.conf
```

This will pass the requests to the statistics.php directly to the php-fpm pool.