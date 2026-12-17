# Checks by stack

Pick the parts the change touches. Skip the rest.

## WordPress

- As the lowest role that should have access, and as one that should not. Admin alone proves little.
- Logged out, in a private window, with page cache on. Does a visitor see someone else's content or a stale form?
- `WP_DEBUG_LOG` on: nothing new in `debug.log` from this code.
- Editor and front end match. Save, reload, edit again. No block recovery message.
- A long title, no image, and no posts at all.
- Forms: submit with an expired or missing nonce. It must be refused.
- Settings saved and loaded again. Plugin deactivated and reactivated without losing data.
- Permalinks still work. New post types or rewrites need a flush once, not on every load.

## WooCommerce

First find out: block or shortcode checkout, and is HPOS on? Test the ones the site uses.

- Full order in gateway test mode: as a guest and with an account, on a phone.
- Simple and variable product. Sale price, coupon and tax if the change touches money. Check the total by hand.
- Express buttons, such as Apple Pay, can skip a checkout step. Does the feature survive that?
- The order screen, customer email and admin email show what they should.
- Reload the thank-you page. Nothing happens twice.
- Failed payment, then a second try. Full and partial refund if money changed.
- Last item in stock, and out of stock.
- Cart, checkout and account pages are not cached.
- Order data is read through WooCommerce methods, so it works with HPOS on.

## Laravel

- The right user, the wrong user, and nobody. Change the ID in the URL to someone else's record.
- Validation: each rule refused once, with a readable message, and old input kept.
- Queue worker running: the job finishes. Make it fail once: it retries safely and lands in `failed_jobs`.
- Migration up, down and up again on a copy with real-looking data.
- `config:cache` and `route:cache` on: still works.
- Query count on a list page with many rows. It should not grow with the rows.
- Mail goes to a catcher, not to real people.
- `laravel.log` has nothing new.

Refreshing or resetting a database wipes it. Check the connection name first, and use a test database only.

## React

- Loading, empty, error and success, each seen on screen. Block the request to see the error.
- Slow network, double click on submit, leaving the page mid-request.
- Load the URL directly, refresh, go back.
- Keyboard only: reach it, use it, close it. Focus goes somewhere sensible.
- No new console errors or warnings, including hydration ones.
- The production build runs, not only the dev server.
- Inside WordPress: no second copy of React, and other blocks on the page still work.
