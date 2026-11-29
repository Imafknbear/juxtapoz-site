A redesign of the Juxtapoz website for an independent creative studio based in New York and London. Made for our Human Computer Interaction (DS 213) finals project.

**Team:** Pauleen Michaela D. Java and LJ Khier D. Rivas

**Live site:** https://imafknbear.github.io/juxtapoz-site/

---

## About the project

The design mixes two ideas:

- **Juxtapoz:** a bold, graphic look with huge condensed headlines, monospace labels, and halftone collage.
- **Renaissance influence:** a softer palette, painted and fresco-style art, an italic serif accent, and arch-shaped image frames, inspired by a Tuscany wedding website we used as a mood reference.

The goal was to keep the studio's loud personality while making the site calmer, more readable, and easier to use.

## Pages

| Page | What it has |
|---|---|
| Home | Hero headline, short intro, and a button to the Work page |
| Work | Six project cards with a working filter (All, Art Direction, Identity, Digital) |
| Studio | Studio statement, services, and team |
| Contact | Enquiry form with error and success messages, plus studio details |
| Project (Chromatic Bodies) | Example project detail page, reached from the first Work card |

## Design system

**Colors**

| Name | Hex |
|---|---|
| Paper | `#EFE9DD` |
| Ink | `#1A1A18` |
| Cobalt | `#2340D8` |
| Dusty rose | `#D9A5A0` |
| Sage | `#A9B79A` |
| Antique gold | `#C9A24A` |
| Pale blue | `#C9D2FF` |

**Fonts (Google Fonts):** Anton (headlines), IBM Plex Mono (labels and navigation), Inter (body text), Cormorant Garamond italic (accent lines).

## HCI decisions

- **Clear location in the site:** the current page is highlighted in the navigation.
- **Visible feedback:** the Contact form shows an error message for missing or invalid fields and a confirmation when sent.
- **Labeled actions:** buttons use text labels such as "See work" and "Get in touch", not icons alone.
- **Readable and accessible:** interactive text is at least 14px, keyboard focus is clearly outlined, the layout adapts to phones and desktops, and a dark mode follows the visitor's device setting.
- **Consistent patterns:** the same header, buttons, card style, and spacing are used on every page.

## Tech

Plain HTML, CSS, and a little JavaScript in one file (`index.html`). No frameworks and nothing to install. Pages switch using the URL hash (for example `#work`), so the browser's back button works.

## Run it locally

1. Download or clone this repository.
2. Open `index.html` in any modern browser.

An internet connection is needed to load the Google Fonts. Without it, the site falls back to default fonts.

## Editing guide

- **Change the colors:** edit the variables at the top of the `<style>` section, under `:root`.
- **Change text:** search for the words you want to change and edit them.
- **Find a page:** search for its ID, for example `id="contact"` or `id="studio"`.
- **Images:** the artwork is embedded in the file as encoded text that starts with `data:image/webp`. Don't edit those lines by hand. To swap an image, replace the whole `src="..."` value.
- **Working together:** tell each other before editing the same file, so changes don't collide.

## Known limitations

- The Contact form only runs in the browser. It doesn't send any email.
- Only the first Work card (Chromatic Bodies) links to a project page.
- The Botticelli artwork from our Figma prototype isn't included here. Blue-toned cutouts and a fresco image are used in its place.
- The site is a coded version of our Figma design, so some spacing and details differ slightly.

## Credits and image sources

- **Cutout art:** collage assets supplied by the team, with backgrounds removed and recolored to a blue duotone. We don't own these images. They are used only for this class project and should be replaced with licensed or public-domain images before any public or commercial use.
- **Public-domain paintings:** the Figma prototype uses cropped Botticelli artwork (*The Birth of Venus*, c. 1485), which is in the public domain.
- **Mood reference:** a Tuscany wedding website design shown for style inspiration only. No part of it is used in this site.
- **Fonts:** Google Fonts (Anton, IBM Plex Mono, Inter, Cormorant Garamond), used under their open licenses.

## Use

This is an educational project and isn't intended for commercial use.
README (2).md…]()
# juxtapoz-site
