# rerun - Design Philosophy & Rules

## Core Philosophy

This is a minimalist Rails application that rejects modern web development bloat. Inspired by sites like [motherfuckingwebsite.com](https://motherfuckingwebsite.com/) and [perfectmotherfuckingwebsite.com](https://perfectmotherfuckingwebsite.com/), we prioritize:

1. **Simplicity over complexity**
2. **Content over decoration**
3. **Performance over features**
4. **Semantic HTML over div soup**
5. **Minimal CSS over frameworks**

## Design Rules

### What We DO

- Use semantic HTML5 elements (`<header>`, `<nav>`, `<main>`, `<article>`, etc.)
- Keep CSS minimal and inline in the layout (< 20 lines)
- Use system fonts for zero latency
- Max-width content for readability (~650px)
- Responsive by default (no media queries needed)
- Orange (#ff6600) for links and highlights only
- Black text on white background

### What We DON'T DO

- ❌ No Tailwind classes in HTML
- ❌ No CSS frameworks (Bootstrap, Foundation, etc.)
- ❌ No JavaScript frameworks (unless absolutely necessary)
- ❌ No custom fonts that require loading
- ❌ No animations or transitions
- ❌ No icon libraries
- ❌ No preprocessors (SASS, LESS, etc.)
- ❌ No build steps for CSS/JS (keep it simple)

## Technical Stack

- **Backend**: Rails 8 with Ruby 3.4
- **Database**: SQLite for local dev, PostgreSQL (PlanetScale) for production
- **Authentication**: Devise + OmniAuth (when needed)
- **Deployment**: Fly.io
- **CSS**: ~20 lines, inline in layout
- **JS**: Only what Rails ships by default (Turbo, Stimulus if needed)

## Color Scheme

- Background: `#fff` (white)
- Text: `#000` (black)
- Links: `#ff6600` (orange)
- Visited links: `#cc5200` (darker orange)
- Highlights: `#ff6600` (orange) - use `<strong>` for occasional emphasis

## Typography

- Font: `system-ui, sans-serif` (use what the OS provides)
- Base size: 18px
- Line height: 1.5
- Headings: line-height 1.2

## Using Color Highlights

Use `<strong>` for occasional punches of orange color. Keep it semantic - only highlight things that deserve emphasis.

Example:
```html
<p>Built with <strong>Rails 8</strong> and <strong>Ruby 3.4</strong></p>
```

Don't overuse it. Black text is the default for a reason.

## Inspiration

- [motherfuckingwebsite.com](https://motherfuckingwebsite.com/)
- [perfectmotherfuckingwebsite.com](https://perfectmotherfuckingwebsite.com/)
- [PlanetScale's minimal homepage](https://planetscale.com)

## Why This Approach?

> "Websites aren't broken by default, they are functional, high-performing, and accessible. You break them."

Modern web development has become unnecessarily complex. This project proves you can build a professional, functional web application without:

- Megabytes of JavaScript
- Complex build pipelines
- CSS-in-JS nonsense
- 500+ npm dependencies
- Hours of framework configuration

**Fast. Simple. Accessible. That's it.**
