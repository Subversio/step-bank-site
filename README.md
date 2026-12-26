# step-bank-site

The public website for the Step Bank app (Android and iPhone): https://step-bank.com

Plain static HTML on GitHub Pages (deployed from `main`, root folder). No build step.

| Path | File | What it is |
|---|---|---|
| `/` | `index.html` | Landing page |
| `/about/` | `about/index.html` | About page (what Step Bank is, and that it isn't a bank) |
| `/privacy/` | `privacy/index.html` | Privacy policy (linked from the app, Health Connect, Google Play and the App Store) |
| `/delete-account/` | `delete-account/index.html` | Account deletion page (Google Play requirement) |
| `/rules/` | `rules/index.html` | House rules (linked from the app) |
| `/add/<username>` | `404.html` | Invite page, when the link doesn't open the app |
| `/.well-known/assetlinks.json` | the same | Lets the app open invite links (app repo docs/16-invite-links.md). Holds the signing key's public fingerprint; Google Play's must be added after the first upload there |
| `/.well-known/apple-app-site-association` | the same | The iPhone version of that: Apple Team ID and bundle ID (app repo docs/17-iphone.md). No file extension |

- `CNAME` sets the custom domain. `.nojekyll` stops Jekyll from hiding `.well-known/`.
- `style.css` is shared by every page. It matches the app's Trail look (app repo docs/13-trail-redesign.md): same colors and font.
- The font (National Park, open license in `fonts/`) is hosted here. Never load fonts or anything else from another site: the
  privacy policy says this site doesn't.
- `img/` holds the app screens: `home`, `today` (Home scrolled to the bottom), `store`, `treat` (buying a snack) and `friends`
  (leaderboard), each `-light.webp` and `-dark.webp`, 720 x 1607. To update one, replace the file. Never show a real friend's data.
- `img/email-trail.png` is the picture in the sign-in emails (drawn by the app repo's `scripts/email/make-emails.mjs`). Don't move or
  delete it: emails already sent load it from here.
- The home page's trail winds on wide screens and is a straight line on phones, like the app's Store.
- Every page has the same header nav (Home, About); mark the current page with `aria-current="page"`.
- Wording: say "Step Bank" or "your steps" / "step balance", never "bank" on its own (Step Bank isn't a financial service).
- When the app starts collecting something new or uses a new service (for example EAS Update), update
  the privacy policy and its "Last updated" date.

The app itself is in the private repo Subversio/step-bank (plan: its docs/08-website-email-and-links.md).
