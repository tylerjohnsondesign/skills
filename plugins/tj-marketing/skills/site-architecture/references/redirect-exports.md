# Redirect exports

Turn the approved redirect map into files someone can load. Make the CSV first, then generate the rules from it, so there is one source.

## 1. redirects.csv

```csv
old,new,code
/blog/sizing/,/guides/hiking-boot-sizing/,301
/product/old-boot/,/product/new-boot/,301
/tag/misc/,,410
```

- Paths only, no domain, starting with `/`. Use full URLs only when the domain changes.
- `code` is 301, or 410 with `new` left empty for pages that are gone for good.
- Write commas in URLs as `%2C`. Keep the query string out. See [Query strings](#query-strings).
- Plain UTF-8, Unix line endings.

Check before you go on: no duplicate `old`, no `old` that is also a `new` (a chain), no row where they match (a loop), and no `old` that is still a live page you want to keep.

## 2. Rules for the place they will live

Make one. Two places with the same rules will disagree within a year.

| Use | When |
|---|---|
| Redirect plugin | Up to a few hundred, and the client should be able to see them |
| `.htaccess` | Apache or LiteSpeed, and someone can edit the file |
| Nginx | Nginx hosting with config access. Managed hosts often have their own redirect screen instead |

Not sure which server it is? Check the `server` response header, then confirm with the host. A CDN can hide it.

### Nginx

`redirects.map`, one line per 301:

```nginx
/blog/sizing/        /guides/hiking-boot-sizing/;
/blog/sizing         /guides/hiking-boot-sizing/;
/product/old-boot/   /product/new-boot/;
/product/old-boot    /product/new-boot/;
```

In the config:

```nginx
# http block
map $uri $redirect_to {
    default "";
    include /etc/nginx/redirects.map;
}

# server block, above the location blocks
if ($redirect_to) { return 301 $redirect_to$is_args$args; }

location = /tag/misc/ { return 410; }
```

List each path with and without its slash, because `map` matches exactly. Hundreds of long paths may need a larger `map_hash_bucket_size`. Run `nginx -t` before reloading.

### .htaccess

Put this **above** the `# BEGIN WordPress` block. WordPress rewrites what is inside its own block.

```apache
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteRule ^blog/sizing/?$ /guides/hiking-boot-sizing/ [R=301,L]
RewriteRule ^product/old-boot/?$ /product/new-boot/ [R=301,L]
RewriteRule ^tag/misc/?$ - [G]
</IfModule>
```

No leading slash in the pattern. Put a backslash before dots and other special characters. `[G]` sends 410. Keep a copy of the working file first, because one typo can take the site down. Nginx ignores `.htaccess` completely.

### Redirect plugin

For the Redirection plugin, a CSV with these columns and no header row: source, target, regex (`0` or `1`), code.

```csv
/blog/sizing/,/guides/hiking-boot-sizing/,0,301
/product/old-boot/,/product/new-boot/,0,301
```

Plugins change their import format, so compare it with the import screen and load two rows first. Add 410s by hand if the import does not take them. SEO plugins have their own format, sometimes only in the paid version.

Caching can keep serving the old page. Clear page cache and CDN after loading.

## Query strings

Old addresses such as `/?p=123` or `/shop?cat=4` do not match a path rule in any of the three. Give them their own rules, and only for the ones with clicks or links.

- Nginx: a second map on `$request_uri`
- Apache: `RewriteCond %{QUERY_STRING}` above the rule
- Plugin: its query string setting

## 3. Test

Load the rules on staging, then run this. Put any staging password in a `~/.netrc` file and add `-n`, not in the script.

```bash
base="https://staging.example.com"
tr -d '\r' < redirects.csv | while IFS=, read -r old new code || [ -n "$old" ]; do
  [ "$old" = "old" ] && continue
  first=$(curl -s -o /dev/null -w '%{http_code}' "$base$old")
  got=$(curl -s -o /dev/null -L --max-redirs 5 -w '%{num_redirects} %{http_code} %{url_effective}' "$base$old")
  case "$new" in http*) dest="$new" ;; *) dest="$base$new" ;; esac
  if [ "$code" = "410" ]; then want="0 410 $base$old"; else want="1 200 $dest"; fi
  [ "$first" = "$code" ] && [ "$got" = "$want" ] && echo "ok    $old" || echo "FAIL  $old  first=$first  got: $got"
done
```

Every line should say `ok`. Run it again on the live site right after the switch. Loading rules on a live site needs a clear yes first.
