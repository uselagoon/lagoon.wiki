GovCMS implements a redis failover in case of the redis container not being available (e.g. during maintenance)

https://github.com/govCMS/govcmslagoon/blob/d451f70d7ad652ebc7caddf16f10f016da3e4df4/.docker/images/govcms7/settings/settings.php#L157-L187


```
if (getenv('LAGOON') {
  $redis = DRUPAL_ROOT . '/sites/all/modules/contrib/redis';

  if (file_exists("$redis/redis.module")) {
    require_once "$redis/redis.module";
    $conf['redis_client_host'] = getenv('REDIS_HOST') ?: 'redis';
    $conf['redis_client_port'] = getenv('REDIS_SERVICE_PORT') ?: 6379;
    $conf['cache_prefix'] = getenv('REDIS_CACHE_PREFIX') ?: getenv('LAGOON_PROJECT') . '_' . getenv('LAGOON_GIT_SAFE_BRANCH');
    try {
      // Ensure that there is a connection to redis.
      $client = Redis_Client::getClient();
      $response = $client->ping();
      if (!strpos($response, 'PONG')) {
        throw new Exception('Invalid redis response.');
      }
      $conf['redis_client_interface'] = 'PhpRedis';
      $conf['lock_inc'] = $contrib_path . '/redis/redis.lock.inc';
      $conf['path_inc'] = $contrib_path . '/redis/redis.path.inc';
      $conf['cache_backends'][] = $contrib_path . '/redis/redis.autoload.inc';
      $conf['cache_default_class'] = 'Redis_Cache';
    } catch (\Exception $e) {
      // Redis is not available for this request we should not configure the
      // redis backend and ensure no cache is used. This will retry next
      // request.
      if (!class_exists('DrupalFakeCache')) {
        $conf['cache_backends'][] = 'includes/cache-install.inc';
      }
      $conf['cache_default_class'] = 'DrupalFakeCache';
    }
  }
}

```