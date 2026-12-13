# Site Skills: Click Shift / Dave Bussell websites and projects

Public AI skill and prompt files for the websites and projects built and run by Dave Bussell and Click Shift Marketing ([clickshift.ca](https://clickshift.ca/)).

Each skill file is a short markdown brief for one site. It covers:
- what the site is and who it is for
- its main features and key pages, with real URLs
- its brand voice and content angles
- a **Live Sources & Data Retrieval** section listing the live site, sitemap, llms.txt or feed where available, and which URL to fetch for which kind of question

The files were compiled on 2026-12-12 from the live sites and their sitemaps. Live pages are always the source of truth, so check them for current details.

## Click Shift and flagship sites

| Skill file | Site | Live URL |
|---|---|---|
| [clickshift.md](clickshift.md) | Click Shift Marketing | https://clickshift.ca |
| [killflare.md](killflare.md) | Killflare | https://killflare.com |
| [biketheparks.md](biketheparks.md) | Bike the Parks | https://biketheparks.com |
| [tradfinder.md](tradfinder.md) | Trad Finder | https://tradfinder.com |
| [wepayforjunk.md](wepayforjunk.md) | We Pay for Junk (SellYourJunk) | https://wepayforjunk.com |
| [countywinetour.md](countywinetour.md) | County Wine Tour | https://countywinetour.com |
| [campaignautomation.md](campaignautomation.md) | Campaign Automation | https://campaignautomation.co |

## Supporting and niche sites

| Skill file | Site | Live URL |
|---|---|---|
| [airqip.md](airqip.md) | airqip | https://airqip.com |
| [audiosqueeze.md](audiosqueeze.md) | Audio Squeeze | https://audiosqueeze.com |
| [auditsales.md](auditsales.md) | AuditSales | https://auditsales.com |
| [audityourhome.md](audityourhome.md) | AuditYourHome (.ca / .com) and AuditYourBuilding | https://audityourhome.ca · https://audityourhome.com · https://audityourbuilding.com |
| [audityoursites.md](audityoursites.md) | Audit Your Sites | https://audityoursites.com |
| [automatesales.md](automatesales.md) | AutomateSales | https://automatesales.co |
| [b2bhighlights.md](b2bhighlights.md) | B2B Highlights | https://b2bhighlights.com |
| [bethepuck.md](bethepuck.md) | Be The Puck | https://bethepuck.com |
| [bookthefalls.md](bookthefalls.md) | Book the Falls | https://bookthefalls.com |
| [ecosteelroofing.md](ecosteelroofing.md) | EcoSteelRoofing | https://ecosteelroofing.ca |
| [guidetooutside.md](guidetooutside.md) | Guide to Outside | https://guidetooutside.com |
| [guiltfreetakeout.md](guiltfreetakeout.md) | Guilt Free Takeout | https://guiltfreetakeout.com |
| [jobsiteaudit.md](jobsiteaudit.md) | JobsiteAudit | https://jobsiteaudit.ca |
| [lekkerbos.md](lekkerbos.md) | Lekker Bos | https://lekkerbos.com |
| [letsbuildabot.md](letsbuildabot.md) | Lets Build a Bot | https://letsbuildabot.com |
| [listyourcar.md](listyourcar.md) | List Your Car | https://listyourcar.ca |
| [listyourspace.md](listyourspace.md) | List Your Space | https://listyourspace.ca |
| [loveyourpackage.md](loveyourpackage.md) | Love Your Package (coming soon) | https://loveyourpackage.com |
| [niagarawineroute.md](niagarawineroute.md) | Niagara Wine Route | https://niagarawineroute.com |
| [proudtowork.md](proudtowork.md) | Proud to Work | https://proudtowork.ca |
| [quiplee.md](quiplee.md) | Quiplee | https://quiplee.com |
| [rigme.md](rigme.md) | RigMe | https://rigme.com |
| [ritualrollers.md](ritualrollers.md) | Ritual Rollers | https://ritualrollers.com |
| [soldonsocial.md](soldonsocial.md) | Sold on Social | https://soldonsocial.com |
| [usparktour.md](usparktour.md) | US Park Tour | https://usparktour.com |

## Client sites built by Click Shift

| Skill file | Site | Live URL |
|---|---|---|
| [mobile-modular.md](mobile-modular.md) | Mobile Modular Portable Storage | https://www.mobilemodularcontainers.com/ |
| [northandnoble.md](northandnoble.md) | North & Noble | https://northandnoble.ca |
| [natureuncovered.md](natureuncovered.md) | Nature Uncovered | https://natureuncovered.com |
| [afosocks.md](afosocks.md) | AFO Socks | https://www.afosocks.com/ |

Click Shift case studies: https://clickshift.ca/work/

## How to use with Grok or Claude

1. **Pick the site.** Open the skill file for the site you are asking about, or give the assistant the raw file URL, for example `https://raw.githubusercontent.com/davebussell/site-skills/main/killflare.md`.
2. **Load it as context.** Paste the file into the chat, attach it to a project or custom instructions, or point an agent at it. The YAML frontmatter `description` says when the file applies.
3. **Pull live data.** Follow the file's **Live Sources & Data Retrieval** section:
   - For a general overview, fetch the site's `llms.txt` if it has one, otherwise the home page.
   - To find new or updated pages, fetch the sitemap and sort the entries by `<lastmod>` where dates are given.
   - For a specific question, find the matching page URL in the sitemap, or use the key page listed in the section, and fetch that page.
   - Where a feed is listed, use it for the latest posts.
4. **Prefer live pages.** If a skill file and a live page disagree, trust the live page.
5. **Writing posts or copy.** Use the brand voice and content angles in the skill file, and link to the live URL.

Example prompt:

> Using the Killflare skill file, what does killflare.com recommend for retrofitting an existing home against wildfire? Fetch the live guide it links to and cite the URL.

## Contributing

Issues and pull requests that correct a URL or a fact are welcome.
