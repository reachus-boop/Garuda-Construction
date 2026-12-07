# Hero and area layout update — 7 December 2026

- Removed the interactive Threads canvas and its animation and pointer listeners from the home, service, and area heroes.
- Added a non-interactive, CSS-only soft light background inspired by React Bits Aurora (https://reactbits.dev/backgrounds/aurora). This is a custom adaptation, not the React component. It uses a slow animation and respects reduced-motion preferences.
- Refined area hero widths and heading wrapping, aligned location article/sidebar layouts, and made the areas card grid fit narrow screens. Shared rules are in `public/premium.css`.
- Updated stylesheet and script version strings for cache refresh. The home project image is retained.
- Checked the areas directory and Avadi locality page in the local browser at desktop width. `node --check public/script.js` and `npm run build` passed. The existing localhost server was already running on port 3030. Mobile visual inspection remains recommended.
- Deployment: changes are local until committed and deployed.
