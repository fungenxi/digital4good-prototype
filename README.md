# Digital4Good website prototype

A clickable prototype of the refreshed Digital4Good portal, GovTech's CSR volunteering programme. It's for trying out and giving feedback; it is not the live portal.

**Try it:** https://fungenxi.github.io/digital4good-prototype/

## What's in it

Home, Find a programme, a programme page, Impact, Community, a story page, About, Log in, Profile and Admin. Go straight to a page by adding `#programmes`, `#impact`, `#community`, `#about`, `#login`, `#profile` or `#admin` to the address. Stories open at `#story/wei-ling` and so on.

## Good to know

- Names, figures and programmes are sample data. Nothing you do is saved or sent anywhere; reload to start again.
- "Log in with TechPass" is simulated. It remembers you're logged in only in your own browser.
- Tinted boxes with a label mark where real photos will go.
- The Official Government Banner and the footer follow the Singapore Government Design System (`@govtechsg/sgds-web-component` 3.34.0, MIT licence).
- Illustrations are from Build Your Own Singaporean by Open Government Products.

## Files

Plain static files, no build step: `index.html` loads each page from `pages/`, with images in `assets/`.
