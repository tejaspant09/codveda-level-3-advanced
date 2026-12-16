# Level 3 verification

Verified locally on 23 November 2026 with Node.js 24.19.0.

- `npm install`: completed; npm reported 0 vulnerabilities.
- `npm test`: 6 component tests passed.
- `npm run build`: optimized landing page, controlled baseline build, ESM library build, and Storybook build all succeeded. Storybook reports its documentation bundle exceeds 500 kB; this warning is recorded and does not affect the main landing-page bundle.
- Performance report and raw Lighthouse HTML/JSON files were captured from this same landing-page source in the main lab on 22 November 2026. Medians are 92 versus 93 with substantial overlap; the report makes no robust score-gain claim. The PNG to WebP change is directly measured at 63.2% fewer image bytes.
- Four Storybook component docs and stories are included. The published package is @tejaspant/still-ui.
- Codveda's confirmation of the conflicting component-library versus Django description is still pending.

## Public links checked on 16 December 2026

[Frontend Lab](https://tejas-frontend-lab.netlify.app/) · [DevFinder](https://tejas-frontend-lab.netlify.app/level-2/) · [Storybook](https://tejas-frontend-lab.netlify.app/library/) · [Still UI on npm](https://www.npmjs.com/package/@tejaspant/still-ui) · [Django authentication demo](https://tejas-django-demo.onrender.com/)

The homepage, registration and sign-in pages responded over HTTPS. Signed-out dashboard requests redirected to sign-in. Live account creation, sign-in with a registered account and password-reset email delivery remain unverified.
