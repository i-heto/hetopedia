# هيتوبيديا / Vedaverse — deployed front end

A copy of this site's front end exactly as it was served on 2026-12-22, moved out of Cloudflare Pages and into GitHub so the project can be worked on again.

## Where it lives

- **Live:** https://hetopedia.cc.cd/ (301s to vedaverse.cc.cd), https://vedaverse.cc.cd/, https://hetopedia.dpdns.org/
- **Cloudflare Pages project:** `hetopedia`
- **pages.dev address:** https://hetopedia.pages.dev/
- **Fetched:** 2026-12-22, Africa/Cairo (all times 16:57-17:05)
- **Files:** 39 (938,618 bytes)

## What this is

Arabic encyclopedia of Egyptian places and topics, with search, lists, nearby and submit flows.

## What is not here

hetopedia.cc.cd redirects everything to vedaverse.cc.cd, so vedaverse is the host that was mirrored. Articles are rendered by the Worker named hetopedia, which also routes both domains; the article text lives in the D1 databases hetopedia / hetopedia-regen / hetopedia-team. None of that is here.

Cloudflare Pages deployments for this project were **direct uploads**, not builds from a Git repository. Cloudflare therefore only ever held the finished output, and it does not give the source back. Anything that ran on the server side has to be rewritten from scratch; this folder is the browser-side half only.

## How it was collected

- Every file was fetched over HTTPS from the live domain, following links, script/style tags, images, fonts and manifest references on the same host, and written to the same path it is served at.
- Query strings such as `app.js?v=68` are cache-busters for the same file; the file is stored once, at its plain path, and the HTML that references it is unchanged.
- Every saved file was fetched a second time and its SHA-256 compared; the results are in `FILES.md` and in `site-manifest.json` (next to this README).
- Nothing in Cloudflare was changed, deployed or deleted.

Requests that were not saved (routed, 404, or skipped on purpose):

- `https://vedaverse.cc.cd/electricity-grid` — skipped page-limit
- `https://vedaverse.cc.cd/medical-waste-management-egypt` — skipped page-limit
- `https://vedaverse.cc.cd/fintech-sector` — skipped page-limit
- `https://vedaverse.cc.cd/search?q=%D8%AC%D8%BA%D8%B1%D8%A7%D9%81%D9%8A%D8%A7` — skipped page-limit
- `https://vedaverse.cc.cd/search?q=%D8%B3%D9%8A%D9%86%D9%85%D8%A7%20%D9%88%D8%AA%D9%84%D9%81%D8%B2%D9%8A%D9%88%D9%86` — skipped page-limit
- `https://vedaverse.cc.cd/search?q=%D8%B9%D9%84%D9%88%D9%85` — skipped page-limit
- `https://vedaverse.cc.cd/search?q=%D8%A3%D8%AF%D8%A8` — skipped page-limit
- `https://vedaverse.cc.cd/search?q=%D8%B1%D9%8A%D8%A7%D8%B6%D8%A9` — skipped page-limit
- `https://vedaverse.cc.cd/search?q=%D8%A7%D9%82%D8%AA%D8%B5%D8%A7%D8%AF` — skipped page-limit
- `https://vedaverse.cc.cd/search?q=%D8%AA%D9%82%D9%86%D9%8A%D8%A9` — skipped page-limit
- `https://vedaverse.cc.cd/search?q=%D9%85%D9%88%D8%B3%D9%8A%D9%82%D9%89` — skipped page-limit
- `https://vedaverse.cc.cd/search?q=%D8%B7%D8%A8` — skipped page-limit

## Files

See [FILES.md](FILES.md) for every path with its size and SHA-256.

