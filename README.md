# step-bank-site

The public website for the Step Bank Android app: https://step-bank.com

Plain static HTML on GitHub Pages (deployed from `main`, root folder). No build step.

| Path | File | What it is |
|---|---|---|
| `/` | `index.html` | Landing page |
| `/privacy/` | `privacy/index.html` | Privacy policy (linked from the app, Health Connect and Google Play) |
| `/delete-account/` | `delete-account/index.html` | Account deletion page (Google Play requirement) |
| `/add/<username>` | `404.html` | Invite-link fallback when the app isn't installed |
| `/.well-known/assetlinks.json` | not added yet | Android App Links (app repo docs/08 section 8.5) |

- `CNAME` sets the custom domain. `.nojekyll` stops Jekyll from hiding `.well-known/`.
- `style.css` is shared by every page. Colors match the app's `src/lib/theme.ts`.
- When the app starts collecting something new or uses a new service (for example EAS Update), update
  the privacy policy and its "Last updated" date.

The app itself is in the private repo Subversio/step-bank (plan: its docs/08-website-email-and-links.md).
