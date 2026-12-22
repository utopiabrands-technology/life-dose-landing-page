# lifedose website

Scroll-driven site for lifedose (Wellness, Precisely Dosed). Plain HTML, CSS and JS. No build step.

- `index.html`: the whole page (hero scroll stage, Why, Formula, Story, Range, Products, Stories, footer).
- `frames/`: 64 WebP frames cut from the generated hero video. The first image loads on arrival. The rest load when visitors start scrolling through the hero.
- `assets/`: logos, product cutouts and photography.

GSAP, ScrollTrigger and Lenis load from a CDN, so the page needs an internet connection.

## Run locally

Serve the folder over HTTP (frames and images load by relative path):

```
npx serve .
```

## Before launch

- Serve `robots.txt` and `sitemap.xml` at the root of `https://www.lifedose.com/` alongside the homepage.
- Add the verified Amazon product and storefront URLs and update the corresponding CTA labels. Until then, the CTAs lead to on-page product information.
- Connect the newsletter and fill the Contact, Shipping, and FAQ links, or hide those controls until the destinations are ready.
- Have the product owner verify the serving information, dietary badges, social profiles, and any remaining supplement claims before publication.
- Test the public HTTPS URL and redirects, confirm the production response permits indexing, and submit the sitemap in Google Search Console.
