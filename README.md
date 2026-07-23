# FES — Onboarding Process

FES Platform Workspace — a self-contained, front-end prototype of the FES onboarding platform.

## Live preview
Open **`index.html`** (redirects to the landing page). The full flow is:

**Landing → Login → Portal**

On the login screen you can choose a demo role:

- **Super Admin** — Platform Overview home, Organizations, global Products/Services with detail pages, global Organization Settings.
- **Org Admin** — organization workspace, Programs, Products, Services, Users, Roles, MoU, Org Settings.
- **Regular User** — My Workspace, My Programs, My Products.

## Files
| File | Purpose |
|------|---------|
| `index.html` | Entry point (redirects to landing) |
| `landing.html` | Marketing landing page |
| `login.html` | Login + registration + onboarding |
| `portal.html` | The full application (all modules) |

No build step — everything is plain HTML/CSS/JS. The design is responsive across desktop, tablet, and mobile.
