# SignalFunnelLabs website

Light, single-page marketing site for SignalFunnelLabs: post-click ad revenue systems (CRO + GEO).

It is plain HTML, CSS and a little JavaScript in one file. There is no build step and nothing to install. Fonts and images are self-hosted, so the page makes no third-party requests except the form submit.

## Files

- `index.html` is the whole site. CSS and JS are inlined.
- `assets/fonts/` holds Satoshi (variable), Instrument Serif italic and JetBrains Mono as woff2 files.
- `assets/img/` holds the hero glass funnel (AVIF and WebP, 720 and 1168 px), the villa photo for the before/after demo, and `og.jpg` for link previews.
- `favicon.svg` is the tab icon.
- `404.html` is the not-found page GitHub Pages serves automatically.
- `robots.txt` and `sitemap.xml` are for search engines.
- `.nojekyll` tells GitHub Pages to serve the files as they are.
- `design/` holds design sources and is not needed by the live site. `design/wireframes/` has the wireframe and the design plan for this version.

## Performance

Lighthouse (mobile, simulated throttling): Performance 99, Accessibility 100, Best Practices 100, SEO 100. The page transfers about 200 KB in total. Keep it that way:

- Export new images as AVIF with a WebP fallback, sized to how they display.
- Give every `<img>` a `width` and `height`, and add `loading="lazy"` below the first screen.
- Avoid adding scripts from other sites. Each one costs speed.

## Put it live on your domain with GitHub Pages

1. In the repo, open **Settings > Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then save.
3. Under **Custom domain**, enter your domain and save. GitHub adds a `CNAME` file to the repo for you.
4. At your domain registrar, add the DNS records GitHub lists for your domain type (an apex domain uses four `A` records, a `www` subdomain uses a `CNAME` to `quickjune.github.io`).
5. When the certificate is ready, tick **Enforce HTTPS**.

GitHub Pages on a free account needs a public repo. A private repo needs a paid plan.

## Still to fill in

- **Book Call** goes to the teardown form for now. To use a booking link, search `index.html` for `href="#start">Book Call` and the "Book a call" button, and replace `#start` with your Calendly or Cal.com URL.
- **Founder photo:** the founder card shows an "AP" monogram. To use a photo, put it in the `.mono-ring` element.
- **Pricing:** the sprint and partner cards say "Fixed fee" and "Monthly", quoted after the teardown. Edit the `.price` and `.pnote` text to show numbers.
- **Case studies:** there is no case-study section yet. Add one once you have results you can publish.

## Contact form

Pages is static, so the form needs a destination. At the top of the script at the end of `index.html`, set one of:

- `FORM_ENDPOINT` to a form service URL such as a Formspree endpoint, or
- `CONTACT_EMAIL` to open the visitor's email app with the details filled in.

It is currently set to the Formspree endpoint, with `grow@signalfunnellabs.com` as the fallback. With both empty, the form tells the visitor it is not connected and sends nothing.
