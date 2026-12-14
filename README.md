# Shopware 6 on Laravel Cloud

A starter for running a plain Shopware 6.7 store on [Laravel Cloud](https://laravel.com/cloud). It is the `shopware/production` template with the few changes Cloud needs already made: Symfony Messenger runs on a managed queue, media goes to an S3 compatible bucket, and the store scales to zero when nobody visits it.
<img width="1280" height="640" alt="Shopware 6 on Laravel Cloud: App cluster, MySQL database, managed queue and bucket on the canvas" src="https://github.com/user-attachments/assets/2d528387-edce-4efb-9d6e-ccbf8f840c07" />

## What you need

- A [Laravel Cloud](https://cloud.laravel.com) account
- A GitHub account for your copy of this repository
- PHP 8.4, Composer and Docker, but only if you also want to run the store on your own machine

## What is different from the template

- `shopware/deployment-helper` installs Shopware on the first deploy and updates it on every later one.
- `laravel/laravel-cloud-symfony` is registered in `config/bundles.php`. It connects Symfony Messenger to Cloud's managed queues. Until [this fix](https://github.com/laravel/laravel-cloud-symfony/pull/4) is released, `composer.json` takes the package from the branch behind it. Version 0.1.1 can stop a queue worker with an HTTP 410 after a message was retried. Cloud restarts the worker, but the queue shows a warning.
- `config/packages/shopware.yaml` moves media, the compiled theme and sitemaps to the attached bucket in production. Bundle assets stay in `public/bundles` and ship with the image.
- The admin worker is off in production. A managed queue consumes the messages instead.
- `config/packages/monolog.yaml` sends retries and failures of queue messages to stderr, so they show up in the Cloud logs.
- `swag/demo-data` adds a few products, so the storefront is not empty. Remove it for a real store.

## Deploy it in the dashboard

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

![The Shopware 6 storefront with the demo products, served by Laravel Cloud](docs/storefront.png)

## Deploy it with the CLI

The same setup as a script. You need the [Laravel Cloud CLI](https://laravel.com/cloud/docs/cli) and your copy of this repository on GitHub, cloned to your machine.

```
cloud auth
bin/cloud-setup my-store eu-central-1
```

Both arguments are optional. The name defaults to the folder name, the region to `eu-central-1`.

The script creates the application, the database, the bucket, the environment settings and the background process, and then deploys. It asks for an admin password. If you leave it empty, it sets a random one and tells you how to change it.

One step stays in the dashboard: the CLI (0.8.11) cannot create a managed queue for a Symfony app yet. The script stops before the deploy, prints the address of the environment and waits until you have added a queue called `default` there.

The script is new. I ran its steps one after another while writing it, but the password prompt and the wait for the queue have not had a full run yet. Read it before you use it.

## Scale to zero

The App cluster sleeps after five minutes without a request and wakes on the next one. The first request after a sleep takes about one second, the first one after a deploy about four.

The scheduled task runner sleeps with it. Turn on "Wake up interval" in the App cluster settings if scheduled tasks should run without visitors. The managed queue has its own workers and is not affected.

An open console session under Commands keeps the environment awake.

## Good to know

- Install plugins with Composer. A plugin installed through the admin is written to the local disk and is gone after the next deploy.
- The private filesystem (invoices and other documents) is still on the local disk. Give it a private bucket before you take real orders.
- To remove the demo data, uninstall the plugin in the admin first, then run `composer remove swag/demo-data`.
- The Starter plan allows one managed queue per environment, so Shopware's `async` and `low_priority` transports share it.
- A job on a Flex queue may run for 90 seconds at most. Long indexing or import messages need a Pro queue, which starts with the Growth plan.

## Local development

```
docker compose up -d
bin/console system:install --basic-setup
symfony server:start -d
```

Local overrides go into `.env.local`.

## License

MIT, like the Shopware template this is based on. See [LICENSE](LICENSE).
