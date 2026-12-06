# Cloudflare WAF rules for OpenCart and WordPress stores

Practical custom-rule templates for small and mid-size online stores on the Cloudflare Free or Pro plan. They are built around three principles:

- **SEO first.** Googlebot, Bingbot and other verified bots must never be blocked or challenged.
- **Customers first.** Prefer a Managed Challenge to a Block unless the traffic is clearly junk.
- **Few rules.** The Pro plan allows 20 custom rules, so the templates are merged into as few rules as possible.

Replace every `YOUR_...` placeholder before use. Always test a new rule with the action **Log** (or Managed Challenge) first and check Security → Events before switching to Block.

## 1. Block probes for secrets and config files

Action: **Block**

```
(http.request.uri.path contains "/.env") or (http.request.uri.path contains "/.git") or (http.request.uri.path contains "/wp-config") or (http.request.uri.path contains "/config.php.bak") or (http.request.uri.path contains "/phpinfo")
```

These paths never exist on a healthy store, so any request for them is a scan.

## 2. Protect the admin login

Action: **Managed Challenge**

OpenCart (replace `YOUR_ADMIN_FOLDER` with your renamed admin folder, and the IP with your own):

```
(http.request.uri.path contains "/YOUR_ADMIN_FOLDER/" and not ip.src in {YOUR_IP})
```

WordPress:

```
(http.request.uri.path eq "/wp-login.php" and not ip.src in {YOUR_IP})
```

## 3. Disable XML-RPC (WordPress)

Action: **Block**

```
(http.request.uri.path eq "/xmlrpc.php")
```

Skip this rule if you use Jetpack or the WordPress mobile app.

## 4. Challenge search and filter abuse

Action: **Managed Challenge**

Scrapers and bots hammer search and filter URLs because they bypass the cache and load the database.

```
(http.request.uri.query contains "route=product/search" and not cf.client.bot)
```

`cf.client.bot` is true for verified bots such as Googlebot, so search engines are not affected.

## 5. Challenge requests without a user agent

Action: **Managed Challenge**

```
(http.user_agent eq "")
```

## Safety checklist before you enable anything

1. Open Security → Events and look at the last 7 days. Would any of your real customers match the rule?
2. Check that Googlebot and Bingbot are not in the matched traffic.
3. Check payment and shipping callbacks (webhooks). Add an exception by path for them if needed.
4. Keep a way back: note the rule names, so you can disable a rule quickly.

## Real-world result

On a large multilingual OpenCart store (11 languages, millions of products), Cloudflare filtered 2.54 million of 12.61 million requests (about 20%) as unwanted bot traffic between 25 Oct and 9 Nov 2026, while Googlebot and real customers were not affected.

## Need help?

Store slow, under attack, or emails going to spam? See [aegiro.eu](https://aegiro.eu/) or write to info@aegiro.eu.

Maintained by Kirill Astashin, [Aegiro](https://aegiro.eu/).

## License

MIT
