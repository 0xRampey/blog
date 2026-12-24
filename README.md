# Thinking, Slow

Use [Zola 0.23.6](https://github.com/getzola/zola/releases/tag/v0.23.6).
The theme is included. Reading times keep the original 200 words per minute.

## Preview

Run `zola serve` or build the static files and serve them at the root of a host:

```sh
zola build
python3 -m http.server 8000 --bind 127.0.0.1 --directory public
```

Open <http://127.0.0.1:8000/>. The default build uses root-relative links.

## Publish

Set `SITE_ORIGIN` to the final HTTPS origin without a path, then build:

```sh
zola build --base-url "${SITE_ORIGIN:?Set SITE_ORIGIN to the public origin}"
```

Serve only `public/` at the domain root. The origin makes the sitemap and
search index use the public URLs. Keep directory indexes and trailing slashes:
existing links and comment threads use the article paths. For a second host,
build separately with its own origin or redirect each path to its counterpart.
Building here does not publish anything or change where existing addresses point.
