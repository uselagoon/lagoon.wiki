## Drupal 7
Download and install https://www.drupal.org/project/fastly

Configure the Fastly service ID and API token.

Optionally configure the webhooks (so you can ping Slack for instance when a cache purge is sent)

Only URL based purging can be done in Drupal 7 (simple purging).

## Drupal 8/9
Use Composer, at the moment you want to download the latest stable (>= 3.10) version

`composer require drupal/fastly`
Configure the Fastly service ID and API token.

Optionally configure the webhooks (so you can ping Slack for instance when a cache purge is sent)

Both URL based and tag based invalidation can be done with Drupal 8/9. Cache tags should be used where possible.

### Optimal Cache Header Setup
Install the Drupal module https://www.drupal.org/project/http_cache_control

Tune Cache Headers to `cache-control: max-age=600, public, s-maxage=2764800`


### Reverse Proxy and real client IPs

#### Drupal 7
```
$conf['reverse_proxy_header'] = 'HTTP_TRUE_CLIENT_IP';
```

#### Drupal 8
```
 $settings['reverse_proxy'] = TRUE;
 $settings['reverse_proxy_header'] = 'HTTP_TRUE_CLIENT_IP';
```

In case you wouldn't see the TRUE_CLIENT_IP in the headers ask your lagoon administrator to enable the header for you.