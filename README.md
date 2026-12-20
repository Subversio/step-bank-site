# step-bank-site

The public website for the Step Bank Android app: https://step-bank.com

Plain static HTML on GitHub Pages (deployed from `main`, root folder). No build step.

| Path | File | What it is |
|---|---|---|
| `/` | `index.html` | Landing page |
| `/about/` | `about/index.html` | About page (what Step Bank is, and that it isn't a bank) |
| `/privacy/` | `privacy/index.html` | Privacy policy (linked from the app, Health Connect and Google Play) |
| `/delete-account/` | `delete-account/index.html` | Account deletion page (Google Play requirement) |
| `/add/<username>` | `404.html` | Invite-link fallback when the app isn't installed |
| `/.well-known/assetlinks.json` | not added yet | Android App Links (app repo docs/08 section 8.5) |

- `CNAME` sets the custom domain. `.nojekyll` stops Jekyll from hiding `.well-known/`.
- `style.css` is shared by every page. Colors: the "Trail · Peach" palette (chosen 2026-12-20), which the app will adopt too.
- Every page has the same header nav (Home, About); mark the current page with `aria-current="page"`.
- Wording: say "Step Bank" or "your steps" / "step balance", never "bank" on its own (Step Bank isn't a financial service).
- When the app starts collecting something new or uses a new service (for example EAS Update), update
  the privacy policy and its "Last updated" date.

The app itself is in the private repo Subversio/step-bank (plan: its docs/08-website-email-and-links.md).
