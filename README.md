# PWSkills-static-clone-using-TailwindCSS

A minimal, responsive landing page template built with Tailwind CSS. Use this repo as a starting point for marketing pages, product landing pages, or simple promo sites. It's intentionally small and easy to customize.

## Features
- Mobile-first responsive layout
- Built with Tailwind CSS (utility-first, easy to customize)
- Minimal, semantic HTML structure
## Quick start

Prerequisites
- Node.js (>= 14 recommended)
- npm, yarn, or pnpm (any package manager will work)

Clone the repo:
```bash
git clone https://github.com/avkhalkar/PWSkills-static-clone-using-TailwindCSS.git
cd PWSkills-static-clone-using-TailwindCSS
```

Install dependencies:
```bash
npm install
# or
# yarn
# pnpm install
```



If the project uses Tailwind CLI directly, a common local build/watch command is:
```bash
npx tailwindcss -i ./src/input.css -o ./src/output.css --watch
```

Or, run the build command to generate the compiled CSS before starting the project:

```bash
npm run build:css
```

This updates output.css. After the build completes, open index.html using Live Server to run the application. 

## Recommended project structure

```
src/
  index.html
  input.css    # Tailwind entry
  output.css   # Output css file

Icons/  # logos and images

tailwind.config.js
postcss.config.mjs
package.json


```

## Customization

1. Tailwind configuration
   - Open `tailwind.config.js` to customize colors, fonts, breakpoints, and plugins.

2. outputs
   - Edit `src/outputs/input.css` (or your project's CSS entry) to change utilities, add components, or include custom @layer rules.

3. Content & Layout
   - Modify `src/index.html` (or your main template) to update sections: hero, features, testimonials, CTA, footer.

## Accessibility & Performance tips
- Use semantic HTML elements (header, main, footer, nav, section).
- Add alt text for images.
- Optimize images (use modern formats: WebP/AVIF) and lazy-load where appropriate.
- Minimize unused Tailwind utilities when building for production (Tailwind's purge/content setting does this).

## Contributing
Contributions are welcome — open issues or submit pull requests. For larger changes, open an issue first to discuss the approach.

## License
MIT © [avkhalkar](https://github.com/avkhalkar)

## Notes
- This README provides generic commands and guidance. Check `package.json`, `tailwind.config.js` in case of any issue.