# Release by stack

Use the project's own process first. This fills the gaps. Every step on a live site needs a yes.

## WordPress

**Before:** fresh backup of database and files, and know who can restore it. Compare PHP and WordPress versions with local. Check that the repo holds only code the project owns.

**Order:** backup, code, database changes or plugin activation, permalinks if post types changed, then caches: object, page, CDN.

**Rollback:** put the previous code back and clear the caches. Settings, content and custom tables changed by the release stay changed. Restoring the database also loses every post, order and form entry since the backup, so it is the last choice.

**After:** home, one page per changed template, login, one form page. PHP error log. Scheduled tasks still listed.

## WooCommerce

All of the above, and:

**Before:** pick a quiet hour from order history. Check the gateway is in live mode on live, and in test mode on staging. Pending subscription renewals or scheduled actions should not land mid-release.

**Rollback:** never restore an old database over a store that kept taking orders. Fix forward, or undo only the changed data with a tested script.

**After:** product page, add to cart, cart, and the checkout page loads with its payment options. Going further means a real order, so ask who places it and how it gets refunded. Watch that new orders keep arriving at the normal pace, for at least an hour. Check failed orders and failed scheduled actions.

## Laravel

**Before:** new environment variables set on the server. Migrations tested on a copy. If old code will run beside the new database for a moment, add columns first and remove old ones in a later release.

**Order:** backup, maintenance mode only if needed, code, `composer install --no-dev`, front-end build, `php artisan migrate --force`, `php artisan optimize`, `php artisan queue:restart`.

Platforms such as Forge, Vapor and Cloud do some of these already. Read the deploy script before adding any.

**Rollback:** release the previous version, then rebuild caches and restart the queue. `migrate:rollback` can drop columns and the data in them. Read the `down()` method first.

**After:** health page, login, the changed feature, `laravel.log`, `failed_jobs`, queue moving, scheduler running.

## React and static front ends

**Before:** build with production variables. Anything in `VITE_` or `NEXT_PUBLIC_` is public. If the API changes too, release the side that works with both versions first.

**Rollback:** most hosts can switch back to the last deployment in one step. Find that button before you deploy.

**After:** hard refresh in a private window, load an inner URL directly, check the console and failed requests. People with the old page open may ask for files that are gone, so keep the last build's files for a while if the host allows it.

## Plugins and packages

Raise the version in every place it lives, such as the plugin header and the readme. Update the changelog in words a user understands. Tag the release. Test updating from the last version, not only a clean install.
