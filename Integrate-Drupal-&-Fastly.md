# Prerequisites

* A Drupal `7`, `8` or `9` site
* A Fastly service ID
* A Fastly API token with the permission to purge


# Drupal 8 or 9 with cache tag purging

Use Composer to get the latest version of the module

```bash
composer require drupal/fastly
```

You will need to enable the following modules

* `fastlypurger`
* `fastly`
* `purge`
* `purge_ui`
* `purge_processor_lateruntime`
* `purge_processor_cron`
* `purge_queuer_coretags`
* `purge_drush` (useful for purge via drush, here is a [list of commands](https://git.drupalcode.org/project/purge/-/blob/8.x-3.x/README.md#drush-commands))


## Configure the Fastly module

Configure the Fastly service ID and API token, you can use runtime environment variables, or you can edit the settings form found at `/admin/config/services/fastly`:

* `FASTLY_API_TOKEN`
* `FASTLY_API_SERVICE`

A `site ID` is required, the module will generate one for you when you first install it. The idea behind the site ID, is that it is a unique string, which is appended as a cache tag on all requests, and thus you are able to purge a single site from Fastly, even though multiple sites may flow through the same service in Fastly. 

Configure purging like so

<img src="https://i.ibb.co/4gwwdLv/fastly-purge.png" alt="Fastly admin UI for purging">

A 4 character cache tag is plenty for most sites, a 5 character cache tag is likely better for sites with millions of entities (to reduce cache tag collisions).

Soft purging should be used, this means the item in Fastly is marked as stale, rather than being purged so that it can be used in the event the origin is down (with the feature 'serve while stale').

<img src="https://i.ibb.co/MS4sh8b/fastly-stale.png" alt="Fastly admin UI for stale">

Set the Stale Content Options to what makes sense for your site. Minimum 1 hour (`3600`), maximum 1 week `604800`). Generally something like the image above works OK.

<img src="https://i.ibb.co/x1zsZHp/purge-webhook.png" alt="Fastly admin UI for webhooks">

Optionally configure the webhooks (so you can ping Slack for instance when a cache purge is sent).


## Configure the Purge module

Visit the purge page `/admin/config/development/performance/purge`

Set it up, to look something like this

<img src="https://i.ibb.co/FY0LscC/fastly.png" alt="Fastly Admin UI configuration">

What this means is that we will be using Drupal's built in core tag queuer (add tags to the queue), the queue will be stored in the database (default), and the queue will be processed by 

* Cron processor
* Late runtime processor

In order for the cron processor to run, you need to ensure that cron is running on your site. Ideally every minute. You can manually run it in your `cli` pod, to ensure that `purge_processor_cron_cron()` is being executed without errors.

```
[drupal8]production@cli-drupal:/app$ drush cron -v
 ...
 [notice] Starting execution of purge_processor_cron_cron(), execution of node_cron() took 21.16ms.
```

The `Late runtime processor` will run in `hook_exit()` for every page load, this can be useful to process the purges nearly as quickly as they come into the queue.

By having both, you guarantee that purges happen as soon as possible.


## Optimal Cache Header Setup

Install the 2.x version of [HTTP Cache Control](https://www.drupal.org/project/http_cache_control) module 

Tune Cache Headers to `cache-control: max-age=600, public, s-maxage=2764800`

Following Settings should be set in the http_cache_control page:

* Shared cache maximum age : 1 month
* Browser cache maximum age : 10 minutes
* 404 cache maximum age: 15 minutes
* 302 cache maximum age: 1 hour
* 301cache maximum age: 1 hour
* 5xx cache maximum age: no cache

## True client IPs

We configure Fastly to send the actual client IP back on the HTTP header `True-Client-IP`, you can make Drupal respect this header with the following changes in `settings.php`:

```php
$settings['reverse_proxy'] = TRUE;
$settings['reverse_proxy_header'] = 'HTTP_TRUE_CLIENT_IP';
```

## Drush integration

```
 fastly:                                                                                                                             
   fastly:purge:all (fpall)                                                    Purge whole service.                                  
   fastly:purge:key (fpkey)                                                    Purge cache by key.                                   
   fastly:purge:url (fpurl)                                                    Purge cache by Url.     
```

# Drupal 7 with URL based purging

1. Download and install the [Fastly Drupal module](https://www.drupal.org/project/fastly).
2. Configure the Fastly service ID and API token.
3. Optionally configure the webhooks (so you can ping Slack for instance when a cache purge is sent)
4. Only URL based purging can be done in Drupal 7 (simple purging).
5. Alter Drupal's client IP in `settings.php`:

```php
$conf['reverse_proxy_header'] = 'HTTP_TRUE_CLIENT_IP';
```