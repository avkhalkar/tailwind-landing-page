# tailwind-landing-page

A minimal, responsive landing page template built with Tailwind CSS. Use this repo as a starting point for marketing pages, product landing pages, or simple promo sites. It's intentionally small and easy to customize.

## Features
- Mobile-first responsive layout
- Built with Tailwind CSS (utility-first, easy to customize)
- Minimal, semantic HTML structure
- Ready for static-hosting (GitHub Pages, Netlify, Vercel, etc.)

## Quick start

Prerequisites
- Node.js (>= 14 recommended)
- npm, yarn, or pnpm (any package manager will work)

Clone the repo:
```bash
git clone https://github.com/avkhalkar/tailwind-landing-page.git
cd tailwind-landing-page
```

Install dependencies:
```bash
npm install
# or
# yarn
# pnpm install
```

Run the development server
(Depending on your setup this might use Vite, webpack, or a Tailwind CLI watch. Check `package.json` for exact scripts.)
```bash
npm run dev
```

Build for production:
```bash
npm run build
```

Preview production build (if available):
```bash
npm run preview
```

If the project uses Tailwind CLI directly, a common local build/watch command is:
```bash
npx tailwindcss -i ./src/input.css -o ./dist/output.css --watch
```

## Recommended project structure

```
src/
  index.html
    input.css    # Tailwind entry
dist/            # (generated) production assets
  style.css      # Generated output css
Icons/  # logos and images

tailwind.config.js
postcss.config.mjs
package.json
package-lock.json
```

## Customization

1. Tailwind configuration
   - Open `tailwind.config.js` to customize colors, fonts, breakpoints, and plugins.

2. Styles
   - Edit `src/styles/input.css` (or your project's CSS entry) to change utilities, add components, or include custom @layer rules.

3. Content & Layout
   - Modify `src/index.html` (or your main template) to update sections: hero, features, testimonials, CTA, footer.

## Accessibility & Performance tips
- Use semantic HTML elements (header, main, footer, nav, section).
- Add alt text for images.
- Optimize images (use modern formats: WebP/AVIF) and lazy-load where appropriate.
- Minimize unused Tailwind utilities when building for production (Tailwind's purge/content setting does this).

## Troubleshooting
- If styles are missing in production, check `tailwind.config.js` content paths so purge/content includes your HTML/JS files.
- If the build fails, check Node version and installed dependencies; run `npm ci` to install exact versions from lockfile.

## Contributing
Contributions are welcome — open issues or submit pull requests. For larger changes, open an issue first to discuss the approach.

## License
MIT © [avkhalkar](https://github.com/avkhalkar)

## Notes
- This README provides generic commands and guidance. Check `package.json`, `tailwind.config.js`, and any bundler configs in the repo to confirm exact script names and file paths, then adapt the commands above.