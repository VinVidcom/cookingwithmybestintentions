# Cooking With My Best Intentions: static site

Plain HTML and CSS, with no frameworks and no build step needed to publish. Built locally on 2026-12-06. **Nothing has been published, hosted or signed up for.**

Open `index.html` in a browser to preview it, or run `python3 -m http.server` in this folder and go to http://localhost:8000.

## Pages built (20)

| Page | File |
|---|---|
| Home (intro and section grids) | `index.html` |
| About | `about.html` |
| Privacy & affiliate disclosure | `disclosure.html` |
| **Microwave grill plate** section (with the 14-meal long video) | `grill-plate/index.html` |
| Breakfast (12 videos) | `grill-plate/breakfast.html` |
| Burgers, patty melts, hot dogs (9) | `grill-plate/burgers-and-hot-dogs.html` |
| Grilled cheese and sandwiches (11) | `grill-plate/grilled-cheese-and-sandwiches.html` |
| Quesadillas and burritos (6) | `grill-plate/quesadillas-and-burritos.html` |
| Snacks: cheese crisps, fries and more (10) | `grill-plate/snacks-cheese-crisps-and-fries.html` |
| Chicken (8) | `grill-plate/chicken.html` |
| Frozen favorites and sweets (8) | `grill-plate/frozen-favorites-and-sweets.html` |
| How it works and troubleshooting (8) | `grill-plate/how-it-works-and-troubleshooting.html` |
| **Big Horn pizza oven** section | `big-horn-pizza-oven/index.html` |
| Big Horn pizza tips (text only) | `big-horn-pizza-oven/big-horn-pizza-tips.html` |
| Pizza 112 | `big-horn-pizza-oven/pizza-112.html` |
| Pastrami pesto pizza 119 | `big-horn-pizza-oven/pastrami-pesto-pizza-119.html` |
| Pizza 123, cheese under the sauce | `big-horn-pizza-oven/pizza-123-cheese-under-the-sauce.html` |
| **More from my kitchen** section | `more/index.html` |
| Ninja Creami banana soft serve | `more/ninja-creami-banana-soft-serve.html` |
| Hot pepper bacon jam | `more/hot-pepper-bacon-jam.html` |

There are also `sitemap.xml`, `robots.txt` and `css/style.css`.

**Videos:** 78 different public YouTube videos are embedded (77 Shorts plus the long video JPSQSePIw90). They use `youtube-nocookie.com/embed/...` and load lazily. Before building, I checked with yt-dlp that every one is **public** and allows embedding.

**Text:** All captions come from Devon's own YouTube descriptions (the ones written from his captions and audio) or from his video audio transcripts (`Claude Video Work/Retitle/tx/`). I only edited them lightly. The Big Horn tips page uses his own words from `~/Downloads/BigHorn_upload_sheet.tsv`. I left out dough tips (because of the Poco Bero conflict), oven price math, hashtags, "keto", any mention of TikTok or TikTok Shop, and any health claims. Every grill plate page has the line "Never preheat an empty plate for more than 1 minute, and stop if the plate smokes."

**SEO:** Each page has its own `<title>`, meta description, canonical and Open Graph tags, plus JSON-LD:
- `VideoObject` for each embedded video. On multi-video pages these sit inside an `ItemList`.
- `BreadcrumbList` on every page except the home page.
- `WebSite` and `Person` on the home page.
- `Article` on the tips page.

I did **not** add `Recipe` schema on purpose. None of the videos has a measured ingredient list, and made-up quantities would be inaccurate. Add Recipe schema once tested cookbook recipes exist.

## Placeholder domain

Every absolute URL uses **https://example.com**. That covers canonical, og:url, JSON-LD, `sitemap.xml` and `robots.txt`. After choosing a host or domain, find and replace `https://example.com` across all files, or change `BASE` in `_build/build.py` and rebuild.

## Amazon links used (only Amazon-generated links, none built by hand)

| Link | Product | Where it came from | Used on |
|---|---|---|---|
| https://link.amazon/B03vGJm56 | Micro Grill Classic plate (Blue), "The plate I recommend now" | Brief `Claude Video Work/CLAUDE.md` (Devon's Amazon-generated link) and `amazon_links.tsv`. It is also in the long-video description | All grill plate pages |
| https://link.amazon/B05orKMwr | Big Horn indoor pizza oven (B0F8B5QZDP) | Memory `project-youtube-batches.md` (channel link "Pizza oven (paid link)", from Devon's storefront) | All Big Horn pages |
| https://link.amazon/B01SiIS1r | Ninja Creami Scoop & Swirl NC701 | `amazon_links.tsv` (SiteStripe short link) | Creami post |
| https://amzn.to/4CD3H5i | Idea list "Stuff From My Videos" (My Amazon picks; includes the bacon jam) | `amazon_links.tsv` and `storefront_plan.md` | Bacon jam post, More section |

On 2026-12-06 all four links still redirected to Amazon or Amazon's link service. Every link is followed by "(paid link)" and has `rel="sponsored nofollow"`. The footer on every page says "As an Amazon Associate I earn from qualifying purchases."

**Not used:**
- The Fly By Jing link https://link.amazon/B0iYAWyV0. The only Fly By Jing Short (LuZehHsLC50) is still private and scheduled for Dec 9, so I didn't build a Fly By Jing section yet.
- The hand-built `?tag=kaliedevonfar-20` URLs in the brief. They aren't Amazon-generated, so the rule rules them out.
- The untagged recipe-book link `amazon.com/.../dp/B0GF8QTW5D` from old Short descriptions. It isn't an affiliate link and wasn't confirmed, so I left it out.

## LINK NEEDED placeholders (HTML comments in the pages)

- `<!-- LINK NEEDED: Micro Grill MAX extra-large plate -->`: on every grill plate page. Several videos use the extra-large plate.
- `<!-- LINK NEEDED: pizza screen -->`: on the Big Horn tips page.
- `<!-- LINK NEEDED: microplane -->`: on the Big Horn tips page.

To fill one: get the SiteStripe link (Get link, then Short link) for the exact product. Paste it in with "(paid link)" after it, then remove the comment.

## Things Devon needs to do

1. **Choose a host.** Free options: **GitHub Pages**, **Netlify** (drag this folder onto app.netlify.com/drop) or **Cloudflare Pages**. Upload the whole folder. `_build/` is optional (see below).
2. **Domain (optional).** Use a free subdomain from the host, or buy a domain and connect it. Then replace `https://example.com` everywhere (see above).
3. **Tell Amazon about the site (required).** Go to Amazon Associates > Account Settings > *Websites and Mobile Apps* and add the live site URL. Amazon requires every site that carries your links to be listed.
4. Optional: submit `https://YOUR-DOMAIN/sitemap.xml` in Google Search Console.
5. When the Fly By Jing Short (LuZehHsLC50, Dec 9) and more Big Horn Shorts (from Dec 24) go public, they can be added. See `_build/` below.

## `_build/` (optional helper, not needed to publish)

`_build/content.py` holds every caption and link. `_build/build.py` regenerates all pages: `python3 -I _build/build.py`. `_build/meta.tsv` is the video metadata, including the check that each video is public. Edit `content.py` and rebuild to add videos. Only add a video once it's public. Leave `_build/` out of the upload if you like.
