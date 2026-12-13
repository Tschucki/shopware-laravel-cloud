# Shopware 6 on Laravel Cloud

A plain Shopware 6.7 store, created from `shopware/production`, set up to run on [Laravel Cloud](https://cloud.laravel.com).

## What is different from the template

- `shopware/deployment-helper` installs Shopware on the first deploy and updates it on every later one.
- `laravel/laravel-cloud-symfony` is registered in `config/bundles.php`.
- `config/packages/shopware.yaml` moves media, the compiled theme and sitemaps to the attached bucket in production. Bundle assets stay in `public/bundles` and ship with the image.
- The admin worker is off in production. A background process consumes the queue instead.
- `swag/demo-data` adds a few products, so the storefront is not empty. Remove it for a real store.

## Laravel Cloud settings

| Setting | Value |
| --- | --- |
| PHP version | 8.4 |
| Build command | `composer install --no-dev --no-interaction --prefer-dist --optimize-autoloader` |
| Deploy command | `vendor/bin/shopware-deployment-helper run` |
| Database | Laravel MySQL 8.4 |
| Bucket | Public, attached as the default disk |

Custom environment variables:

```
APP_URL=${DEFAULT_URI}
SHOPWARE_SKIP_WEBINSTALLER=1
SYMFONY_TRUSTED_PROXIES=127.0.0.1,REMOTE_ADDR
INSTALL_ADMIN_PASSWORD=<your own password>
```

Background processes on the App cluster:

```
php bin/console messenger:consume async low_priority --time-limit=300 --memory-limit=256M
php bin/console scheduled-task:run --time-limit=300 --memory-limit=256M
```

## Local development

```
docker compose up -d
bin/console system:install --basic-setup
symfony server:start -d
```

Local overrides go into `.env.local`.
