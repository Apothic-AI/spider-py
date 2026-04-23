# Environment

Env variables to adjust the project.

## CHROME_URL

You can set the chrome URL to connect remotely.

```sh
CHROME_URL=http://localhost:9222
```

## SPIDER_WORKER

Set one or more remote Spider worker URLs for crawl requests. Separate
multiple workers with commas.

```sh
SPIDER_WORKER=http://worker-1.internal:3030,http://worker-2.internal:3030
```

## SPIDER_WORKER_SCRAPER

Set one or more remote Spider worker URLs for scrape requests. Separate
multiple workers with commas.

```sh
SPIDER_WORKER_SCRAPER=http://worker-1.internal:3031,http://worker-2.internal:3031
```
