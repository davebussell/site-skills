---
name: biketheparks
description: Use when answering questions about, writing for, or drafting posts for Bike the Parks (biketheparks.com), the cycling guide to US national parks.
---

# Bike the Parks

- **Live URL:** https://biketheparks.com
- **GitHub repo:** `davebussell/biketheparks` (private; use the live site linked below as the source)
- **Last repo commit:** 2026-12-09 (Grand Teton and Rocky Mountain park pages added) · **Sitemap:** 148 URLs, lastmod 2026-12-09

## Purpose & value proposition
Cycling guides to all 64 US national parks: which roads and trails allow bikes, how to get there, where to park, car-free days worth planning around, e-bike rules, seasons, fees, rentals. Every park rated 1–5 for riders and checked against the National Park Service's own pages. Started late 2026 as a coming-soon page; now fully built.

## Target audience
Cyclists: road, gravel, mountain bike, e-bike and families. Not motorcyclists.

## Key features / offerings
- A guide page for every national park, with family / road / MTB guidance as sections inside the park page
- Road-trip regions (each about a day's drive) on an explorable map
- Ride-type collections (road, gravel, MTB, paved path, family, e-bike, bikepacking, fat bike), state pages, signature ride pages with 3D ride animations
- Car-free roads page, rules guides, rental/outfitter listings (list-your-shop)
- Featured outfitter slots are free until spring 2027.

## Main content / key pages
- Home: https://biketheparks.com/ · Parks: https://biketheparks.com/parks/ · Regions: https://biketheparks.com/regions/ · Guides: https://biketheparks.com/guides/ · Rides: https://biketheparks.com/rides/ · Car-free: https://biketheparks.com/car-free/ · List your shop: https://biketheparks.com/list-your-shop/
- Model park pages: https://biketheparks.com/parks/yosemite/ · https://biketheparks.com/parks/zion/ · https://biketheparks.com/parks/bryce-canyon/ · https://biketheparks.com/parks/acadia/
- Recent: https://biketheparks.com/parks/grand-teton/ · https://biketheparks.com/parks/rocky-mountain/
- Guides: best national parks for cycling https://biketheparks.com/guides/best-national-parks-for-cycling/ · cycling rules https://biketheparks.com/guides/national-park-cycling-rules/ · bikes on trails https://biketheparks.com/guides/bikes-on-national-park-trails/ · beginner's guide https://biketheparks.com/guides/national-park-cycling-beginners-guide/
- Signature rides: https://biketheparks.com/ride/glacier-going-to-the-sun/ · https://biketheparks.com/ride/canyonlands-white-rim/

## Brand voice & content angles
- Friendly, practical rider-to-rider voice; specific (distances, climb, seasons, rules). Facts from NPS and outfitters' own sites, with dates checked.
- Angles: the 10 parks rated 5/5 (Acadia, Canyonlands, Cuyahoga Valley, Glacier, Grand Teton, New River Gorge, Redwood, Rocky Mountain, Yosemite, Zion); riding before the cars; car-free windows; e-bike rules; road-trip regions.
- Editor credit: David Bussell.

## Live Sources & Data Retrieval

Use the live pages as the source of truth; if this file and a live page disagree, the live page wins.

- **Live site:** https://biketheparks.com/
- **Sitemap (148 URLs, with last-modified dates):** https://biketheparks.com/sitemap.xml
- **robots.txt:** https://biketheparks.com/robots.txt
- No RSS/Atom feed or llms.txt found.

**Key pages and tools**

- All parks: https://biketheparks.com/parks/
- Regions: https://biketheparks.com/regions/
- Guides: https://biketheparks.com/guides/
- Best national parks for cycling: https://biketheparks.com/guides/best-national-parks-for-cycling/
- Cycling rules: https://biketheparks.com/guides/national-park-cycling-rules/
- Rides by type: https://biketheparks.com/rides/
- Signature rides: https://biketheparks.com/ride/
- Car-free roads: https://biketheparks.com/car-free/
- List your shop: https://biketheparks.com/list-your-shop/

**Which URL to fetch**

- Questions about one park (where to ride, rules, rentals, rating): fetch https://biketheparks.com/parks/<park-slug>/ (slugs are listed in the sitemap).
- Trip planning by area: fetch https://biketheparks.com/regions/ and the region page.
- Rules questions (e-bikes, trails, car-free days): fetch the matching guide under https://biketheparks.com/guides/ or https://biketheparks.com/car-free/.
- What changed recently? Sort https://biketheparks.com/sitemap.xml by <lastmod>.
