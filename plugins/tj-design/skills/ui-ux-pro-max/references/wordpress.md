# WordPress UI guidelines

*Added by Tyler Johnson. Not part of upstream UI/UX Pro Max, so `search.py --stack` does not cover it.*

Block and classic themes, WordPress 7.x. The examples are patterns, not drop-in code. Match the project.

## Tokens

**Define design tokens in theme.json** (High). theme.json presets feed both the editor and the front end as CSS variables.

- Do: Set palette, font sizes and spacing as presets. `"palette": [{"slug":"brand","name":"Brand","color":"#D7261E"}]`
- Don't: Hard-code hex values across stylesheets. `.hero{background:#D7261E}`
- [Docs](https://developer.wordpress.org/themes/global-settings-and-styles/settings/)

**Reference preset variables in CSS** (Medium). Presets print as --wp--preset--{type}--{slug}.

- Do: Use var(--wp--preset--color--brand). `color:var(--wp--preset--color--brand)`
- Don't: Redefine the same value in a second variable. `color:#D7261E`
- [Docs](https://developer.wordpress.org/themes/global-settings-and-styles/settings/)

**Turn off default palettes clients should not use** (Medium). Editors can pick any default color unless it is disabled.

- Do: Set defaultPalette and custom to false for a locked brand. `"color":{"defaultPalette":false,"custom":false}`
- Don't: Leave the full color picker on and hope. `"color":{}`
- [Docs](https://developer.wordpress.org/themes/global-settings-and-styles/settings/color/)

## Typography

**Register fonts in theme.json** (Medium). fontFace entries self-host fonts and load them in the editor too.

- Do: Ship woff2 files in the theme and declare fontFace. `"fontFace":[{"fontFamily":"Anton","src":["file:./assets/fonts/anton.woff2"]}]`
- Don't: Hotlink a font CDN from header.php. `<link href="https://fonts.googleapis.com/...">`
- [Docs](https://developer.wordpress.org/themes/global-settings-and-styles/settings/typography/)

**Use fluid font sizes** (Medium). theme.json can scale headings between a min and a max.

- Do: Enable fluid typography and set min and max on large sizes. `"fluid":{"min":"2.5rem","max":"6rem"}`
- Don't: Write separate media queries for every heading. `@media(max-width:600px){h1{font-size:40px}}`
- [Docs](https://developer.wordpress.org/themes/global-settings-and-styles/settings/typography/)

## Layout

**Set content and wide widths once** (Medium). contentSize and wideSize control constrained layouts and alignments.

- Do: Set layout.contentSize and layout.wideSize. `"layout":{"contentSize":"720px","wideSize":"1280px"}`
- Don't: Add a max-width wrapper div inside every block. `<div class="container">`
- [Docs](https://developer.wordpress.org/themes/global-settings-and-styles/settings/layout/)

**Support wide and full alignment** (Medium). Full-bleed sections need align support in classic themes.

- Do: Call add_theme_support for align-wide in classic themes. `add_theme_support( 'align-wide' );`
- Don't: Break out of the container with negative margins. `.hero{margin:0 -50vw}`
- [Docs](https://developer.wordpress.org/block-editor/how-to-guides/themes/theme-support/)

## Blocks

**Use patterns for repeated sections** (Medium). Patterns give editors a designed starting point that stays editable.

- Do: Register hero, feature and CTA patterns in /patterns. `patterns/hero.php with a pattern header`
- Don't: Paste raw HTML into a Custom HTML block. `<!-- wp:html --><div class="hero">`
- [Docs](https://developer.wordpress.org/themes/patterns/)

**Match the editor to the front end** (High). Editors make bad choices when the editor looks different.

- Do: Load the theme styles in the editor. `add_editor_style( 'style.css' );`
- Don't: Style only the front end. `// no editor styles`
- [Docs](https://developer.wordpress.org/reference/functions/add_editor_style/)

**Print block wrapper attributes** (High). Alignment, spacing and color controls only work when the wrapper attributes print.

- Do: Echo get_block_wrapper_attributes() on the outer element in render.php. `<section <?php echo get_block_wrapper_attributes(); ?>>`
- Don't: Write a static class on the wrapper. `<section class="my-block">`
- [Docs](https://developer.wordpress.org/reference/functions/get_block_wrapper_attributes/)

**Offer block styles instead of custom classes** (Medium). Editors pick a named style from the sidebar and do not need to remember class names.

- Do: Register variations with register_block_style. `register_block_style( 'core/button', [ 'name'=>'outline-bold', 'label'=>'Outline bold' ] );`
- Don't: Tell the client to type a CSS class. `Additional CSS class: btn-outline-2`
- [Docs](https://developer.wordpress.org/reference/functions/register_block_style/)

## Templates

**Keep changes in a child theme** (High). Parent theme updates erase direct edits.

- Do: Create a child theme or use hooks. `Template: parenttheme`
- Don't: Edit the parent theme. `wp-content/themes/parenttheme/header.php edited`
- [Docs](https://developer.wordpress.org/themes/advanced-topics/child-themes/)

**Split classic templates into parts** (Medium). Shared parts keep cards and headers consistent.

- Do: Use get_template_part with arguments. `get_template_part( 'parts/card', null, [ 'id' => $id ] );`
- Don't: Copy card markup into each template. `<div class="card"> copied in archive.php and search.php`
- [Docs](https://developer.wordpress.org/reference/functions/get_template_part/)

## Security

**Escape every value in templates** (High). Design markup prints user and editor content.

- Do: Use esc_html esc_attr esc_url or wp_kses_post at output. `<h2><?php echo esc_html( $title ); ?></h2>`
- Don't: Echo raw fields. `<h2><?php echo $title; ?></h2>`
- [Docs](https://developer.wordpress.org/apis/security/escaping-data/)

## Images

**Print images with wp_get_attachment_image** (High). It adds srcset, sizes, width, height and alt.

- Do: Pass a registered size and a sizes attribute. `echo wp_get_attachment_image( $id, 'large' );`
- Don't: Write an img tag with the full-size URL. `<img src="<?php echo $url; ?>">`
- [Docs](https://developer.wordpress.org/reference/functions/wp_get_attachment_image/)

**Register image sizes that match the design** (Medium). Cards crop unevenly without a fixed ratio.

- Do: Add a cropped size for each card ratio. `add_image_size( 'card', 800, 600, true );`
- Don't: Rely on the editor to upload matching images. `height:auto on mixed images`
- [Docs](https://developer.wordpress.org/reference/functions/add_image_size/)

**Do not lazy load the hero image** (High). The largest image above the fold should load first.

- Do: Set fetchpriority high and loading eager on the hero. `wp_get_attachment_image( $id, 'full', false, [ 'fetchpriority'=>'high', 'loading'=>'eager' ] );`
- Don't: Lazy load every image on the page. `[ 'loading'=>'lazy' ] on the hero`
- [Docs](https://developer.wordpress.org/reference/functions/wp_get_attachment_image/)

## Performance

**Load assets only where they are used** (Medium). Plugins and themes often load everything on every page.

- Do: Enqueue conditionally or declare assets in block.json. `if ( is_page( 'map' ) ) wp_enqueue_script( 'map' );`
- Don't: Enqueue every script site-wide. `wp_enqueue_script( 'map' ); on all pages`
- [Docs](https://developer.wordpress.org/reference/functions/wp_enqueue_script/)

**Defer front-end scripts** (Medium). wp_enqueue_script supports a loading strategy.

- Do: Pass strategy defer in the args array. `wp_enqueue_script( 'menu', $src, [], '1.0', [ 'strategy'=>'defer' ] );`
- Don't: Print script tags in header.php. `<script src="menu.js"></script>`
- [Docs](https://developer.wordpress.org/reference/functions/wp_enqueue_script/)

## Interaction

**Use the Interactivity API for block behavior** (Medium). It shares state between blocks without shipping a framework.

- Do: Add data-wp- directives and a view script module. `data-wp-on--click="actions.toggle"`
- Don't: Ship a React bundle to open an accordion. `import { createRoot } from 'react-dom/client'`
- [Docs](https://developer.wordpress.org/block-editor/reference-guides/interactivity-api/)

## Navigation

**Build menus that work from the keyboard** (High). Submenus that open only on hover lock out keyboard and touch users.

- Do: Use a button with aria-expanded for each submenu. `<button aria-expanded="false">Shop</button>`
- Don't: Open submenus with hover CSS only. `li:hover > ul{display:block}`
- [Docs](https://developer.wordpress.org/themes/classic-themes/functionality/navigation-menus/)

## Accessibility

**Add a skip link and landmarks** (High). Keyboard users need to jump past the header.

- Do: Place a skip link first and use main nav and footer elements. `<a class="skip-link" href="#main">Skip to content</a>`
- Don't: Wrap the page in anonymous divs. `<div id="content">`
- [Docs](https://developer.wordpress.org/themes/classic-themes/functionality/accessibility/)

**Use screen-reader-text for hidden labels** (High). Icon-only controls need a text name.

- Do: Include the class and its CSS in the theme. `<span class="screen-reader-text">Search</span>`
- Don't: Hide the label with display none. `<span style="display:none">Search</span>`
- [Docs](https://developer.wordpress.org/themes/classic-themes/functionality/accessibility/)

## Admin

**Build admin screens from WordPress components** (Medium). Custom admin styling looks broken after core updates.

- Do: Use core components and admin classes. `import { Button, Card } from '@wordpress/components';`
- Don't: Apply the marketing design to wp-admin. `.wrap{background:linear-gradient(...)}`
- [Docs](https://developer.wordpress.org/block-editor/reference-guides/components/)

## Content

**Design for missing and long content** (Medium). Editors will skip the image and write long titles.

- Do: Handle no image, no excerpt and a two-line title. `if ( has_post_thumbnail() ) the_post_thumbnail( 'card' );`
- Don't: Assume every field is filled. `the_post_thumbnail(); with a fixed-height gap`
- [Docs](https://developer.wordpress.org/reference/functions/has_post_thumbnail/)
