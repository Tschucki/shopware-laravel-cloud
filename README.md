# Shopware 6 on Laravel Cloud

A starter for running a plain Shopware 6.7 store on [Laravel Cloud](https://laravel.com/cloud). It is the `shopware/production` template with the few changes Cloud needs already made.

## What is different from the template

- `shopware/deployment-helper` installs Shopware on the first deploy and updates it on every later one.
- `laravel/laravel-cloud-symfony` is registered in `config/bundles.php`. It connects Symfony Messenger to Cloud's managed queues.
- `config/packages/shopware.yaml` moves media, the compiled theme and sitemaps to the attached bucket in production. Bundle assets stay in `public/bundles` and ship with the image.
- The admin worker is off in production. A managed queue consumes the messages instead.
- `swag/demo-data` adds a few products, so the storefront is not empty. Remove it for a real store.

## Deploy it

1. Copy this repository into one of your own.
2. In Laravel Cloud, create an application from that repository. Do not deploy yet.
3. Open the environment settings and set:

   | Setting | Value |
   | --- | --- |
   | PHP version | 8.4 |
   | Deploy command | `vendor/bin/shopware-deployment-helper run` |

4. On the canvas, add:

   | Resource | Value |
   | --- | --- |
   | Database | Laravel MySQL 8.4 |
   | Bucket | Public, attached as the default disk |
   | Managed queue | Name `default` |

5. Add these custom environment variables. Cloud has already created `APP_SECRET`.

   ```
   APP_URL=${DEFAULT_URI}
   SHOPWARE_SKIP_WEBINSTALLER=1
   SYMFONY_TRUSTED_PROXIES=127.0.0.1,REMOTE_ADDR
   INSTALL_ADMIN_PASSWORD=<your own password>
   MESSENGER_TRANSPORT_LOW_PRIORITY_DSN=${MESSENGER_TRANSPORT_DSN}
   ```

6. Open the App cluster and add a background process with this custom command:

   ```
   php bin/console scheduled-task:run --time-limit=300 --memory-limit=256M
   ```

7. Deploy. The first deploy installs Shopware and takes about four minutes.

The storefront is at the `laravel.cloud` address of the environment, the admin at `/admin`. The user is `admin`, the password is the one from step 5.

## Scale to zero

The App cluster sleeps after five minutes without a request and wakes on the next one. The first request after a sleep takes about four seconds.

The scheduled task runner sleeps with it. Turn on "Wake up interval" in the App cluster settings if scheduled tasks should run without visitors. The managed queue has its own workers and is not affected.

An open console session under Commands keeps the environment awake.

## Good to know

- Install plugins with Composer. A plugin installed through the admin is written to the local disk and is gone after the next deploy.
- The private filesystem (invoices and other documents) is still on the local disk. Give it a private bucket before you take real orders.
- To remove the demo data, uninstall the plugin in the admin first, then run `composer remove swag/demo-data`.

## Local development

```
docker compose up -d
bin/console system:install --basic-setup
symfony server:start -d
```

Local overrides go into `.env.local`.
