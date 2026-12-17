# Question banks

Pick what the repo has not already answered. Skip the rest.

## Any project

- What happens today without this? What is the workaround?
- Who must never see or do this?
- What does the second-most-common user need that the first does not?
- When it fails at 2am, who finds out, and how?
- What would make you turn it off a week after launch?
- Which existing data does this change, and can that be undone?

## WordPress

- **Theme or plugin?** If it should survive a theme change, it belongs in a plugin.
- **Who edits it?** Block editor, classic editor, ACF fields, a page builder, or nobody?
- **Content model:** post type, taxonomy, options, user meta or custom table? What queries or sorts it later?
- **Block or classic theme?** Do tokens come from `theme.json`?
- **Hosting:** what page cache, object cache and CDN sit in front? What on this page differs per visitor?
- **Roles:** which capability gates it? Do editors or shop managers need it?
- **Multisite or multilingual,** now or soon?
- **Updates:** which third-party plugin does this hook into, and what if that plugin changes?

## WooCommerce

- **Checkout:** block or shortcode? Extensions hook into the two differently, so this changes the build.
- **Orders:** is HPOS on? Does anything on the site still read orders from post meta?
- **Products:** simple, variable, subscription, bundle, virtual? Where does the feature not apply?
- **Money:** does it change price, tax, shipping or discount? In what order against coupons? What happens on a partial refund?
- **Payments:** which gateways, and do express buttons such as Apple Pay skip the step you are changing?
- **Customers:** guests, accounts, wholesale roles? What does a guest lose?
- **Emails and admin:** does it show in order emails, the order screen, exports and the packing slip?
- **Connected systems:** ERP, fulfillment, accounting, feeds? Which one breaks if order data changes shape?
- **Testing:** is there a staging store with a gateway in test mode?

## Laravel

- **Frontend:** Blade, Livewire or Inertia (React or Vue)? Match what exists, or is this the first of something?
- **Auth and access:** which guard, and is the rule a policy, a gate or a role package? Any multi-tenant scoping?
- **Sync or queued?** What does the user see while it runs? Is the job safe to run twice?
- **Data:** new tables or columns, backfill, soft deletes, and how many rows in a year?
- **Outside services:** what happens on a timeout? Who retries?
- **Surface:** web only, or also an API, a console command or a schedule?
- **Deploy:** can migrations run with the old code still serving?

## React

- **Where does the state live?** URL, server cache, form, or shared client state? What survives a refresh?
- **Rendering:** client only, server rendered or static? Does search traffic need this page?
- **Data:** how fresh must it be? Optimistic update or wait for the server?
- **Loading, empty, error:** what does each one show, and can the user retry?
- **Reuse:** is there a component library here already? Is this a new pattern or a variant?
- **Inside WordPress:** is it a block, an admin screen or a front-end island? Use the React that WordPress ships?
- **Access:** keyboard path, focus after open and close, screen reader announcement?
