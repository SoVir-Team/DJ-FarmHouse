# Sudhindra & Kavitha · House Warming invitation

A static one-page site. No build step and nothing to install.

## Deploy to Vercel (when you are ready)

Option A, from this folder:

    npx vercel          # preview link
    npx vercel --prod   # public link

Option B: push this folder to a GitHub repository and import it at vercel.com/new.
Framework preset "Other"; leave the build and install commands empty. `vercel.json`
already points Vercel at `invitation/`.

## After the first deploy: link preview on WhatsApp

In `invitation/index.html`, change the `og:image` line to the full address, e.g.
`https://your-project.vercel.app/og-image.jpg`, then deploy again. WhatsApp does not
show the picture with a relative address.

## Where to change details (all in `invitation/index.html`)

- Function times, map link: the settings block near `mapsUrl` (`nightTime` etc.).
- Address, names, dates: the text in the page itself (search for it).
- Map picture: `map-kundapura.jpg` (currently a placeholder location).

## Preview on your computer

    python -m http.server 5317 --directory invitation

Then open http://localhost:5317
