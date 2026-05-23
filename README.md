# Discrete Pleasures

Website for **discretepleasures.store**, deployed on Vercel.

## Status

`index.html` is a **temporary placeholder** (a "launching soon" page). It should be
replaced with the real *Discrete Pleasures* design once that file is available.

## Stack

Static site — plain HTML/CSS, no build step. Vercel serves `index.html` directly.

## Deploying

This repo is intended to be connected to the Vercel project that owns the
`discretepleasures.store` domain. Once connected:

- Pushes to the production branch (`main`) deploy to production.
- Pull requests get preview deployments.

`vercel.json` enables clean URLs and disables trailing slashes.

## Custom domain / DNS

`discretepleasures.store` points at Vercel via:

- **A** record on `@` → `76.76.21.21`
- **CNAME** record on `www` → `cname.vercel-dns.com`
