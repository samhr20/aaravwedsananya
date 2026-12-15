# Aarav & Ananya — Wedding Invitation

A single-file, no-build, no-backend site. Everything (CSS, JavaScript, wedding data) lives in `index.html`; photos live in `assets/`.

## Run locally
Open `index.html` in a browser, or serve the folder (recommended, so audio and sharing behave like production):

    python3 -m http.server 8000      # then visit http://localhost:8000

## Deploy (static hosting)
Upload the whole folder (`index.html` + `assets/`) to any static host: Netlify Drop, Cloudflare Pages, GitHub Pages, Vercel, or any web server. Then, in `index.html`:
1. Set `publicUrl` in the CONFIG block to the live address.
2. Uncomment/replace the `og:url` and `og:image` meta tags with absolute URLs (e.g. `https://your-domain/assets/couple-hero.jpg`).
3. Publish only after both families have approved. The page carries `noindex, nofollow`, which only asks search engines not to list it. It is NOT privacy protection: anyone with the link can open it.

## Asset manifest
| File | Status | Used for |
|---|---|---|
| `assets/couple-hero.jpg` | supplied (first photo) | hero arch, soft blurred background, social preview |
| `assets/prewedding-01.jpg` | supplied | gallery |
| `assets/prewedding-02.jpg` | supplied | gallery |
| `assets/prewedding-03.jpg` | supplied (extra) | gallery |
| `assets/prewedding-04.jpg` | supplied (extra) | gallery |
| `assets/aarav-portrait.jpg` | **not supplied** | groom card (hidden until added) |
| `assets/ananya-portrait.jpg` | **not supplied** | bride card (hidden until added) |
| `assets/families-together.jpg` | **not supplied** | families section (hidden until added) |
| `assets/perfect-instrumental.mp3` | **not supplied** | music play/pause/mute (hidden until added) |

To switch a missing file on: put it in `assets/`, then set its path (and, for the family photo, `w`, `h`, `alt`) in the CONFIG block.

## Missing-data checklist
- [ ] Portraits: aarav-portrait.jpg, ananya-portrait.jpg
- [ ] Family photo: families-together.jpg (plus alt text)
- [ ] Licensed music file: perfect-instrumental.mp3 (confirm licence covers public web use)
- [ ] Mata Pujan and Baraat/Pheras: not in the brief, so omitted (add objects to `events`)
- [ ] Blessings text for the closing section (`blessing`) — none supplied, so none shown
- [ ] Confirm the invitation line "Together with their families" (proposed wording)
- [ ] Confirm the RSVP number +91 98765 43210 is the real WhatsApp number
- [ ] Maps: all events use the one supplied link (`?q=Manesar+Gurugram`); a pin on the exact venue would be better
- [ ] Addresses: the brief gives "NH-8, Manesar, Gurugram, Haryana" for three events and the fuller "NH-8, Near Manesar, Gurugram, Haryana 122051, India" for the main ceremony. The Wedding Ceremony uses the fuller one; confirm.
- [ ] Colour swatches: only colour names were supplied; the hex values are my interpretation (edit `colors`)
- [ ] Gallery captions/alt text are plain descriptions of each photo; edit as you like
- [ ] Public URL + absolute og:image after deployment
- [ ] Written approval from both families before publishing

## Behaviour notes
- Times are converted from Asia/Kolkata to UTC for Google Calendar links and `.ics` files. Calendar buttons open a draft; nothing is added automatically.
- RSVP opens WhatsApp with a drafted message; the guest must press send. Nothing is stored or submitted by the page.
- Music never autoplays; controls appear only if the audio file actually loads.
- Without JavaScript, a plain summary of the schedule is shown.
