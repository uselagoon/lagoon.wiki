Create a file `location_append.conf`

```
location = /core/modules/statistics/statistics.php {
        fastcgi_pass   ${NGINX_FASTCGI_PASS:-php}:9000;
}
```
In your `nginx.dockerfile` add the configuration file as a helper as a location_append (see https://github.com/amazeeio/lagoon/blob/master/images/nginx-drupal/drupal.conf#L57):

```
COPY .nginx-conf/statistics-passthru.conf /etc/nginx/conf.d/drupal/location_append.conf
```

This will pass the requests to the statistics.php directly to the php-fpm pool.