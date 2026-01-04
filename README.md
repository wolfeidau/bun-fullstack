# Bun Fullstack Demo

A demonstration of Bun's integrated fullstack development server with React, Tailwind CSS, and shadcn components.

## Features

- **Integrated Dev Server**: HTML imports as routes with automatic bundling of frontend assets
- **React Integration**: Client-side React rendering with hot module reloading (HMR)
- **API Routes**: Define backend endpoints with HTTP method handlers and dynamic routes
- **TailwindCSS**: Utility-first CSS framework for styling
- **shadcn Components**: Pre-built, accessible UI components
- **Hot Reloading**: Instant updates during development with console streaming to terminal
- **Single Bundler**: One tool for bundling frontend, backend, and assets

## Getting Started

Using the server with multiple endpoint html files.

```bash
bun install
bun --hot app.ts
```

Running the html files directly using bun.

```bash
bun run --hot public/index.html public/dashboard.html
```

Visit `http://localhost:3000` in your browser.

## Project Structure

- `app.ts` - Fullstack server entry point
- `src/` - Frontend and backend source code
- `public/` - Static HTML files and assets
- `components/` - Reusable UI components

## Building for Production

```bash
bun build app.ts
```

This pre-bundles your fullstack application ahead of time with minification and optimization enabled.

## Learn More

- [Bun Fullstack Docs](https://bun.com/docs/bundler/fullstack)
- [Bun Tailwind Plugin](https://bun.com/docs/bundler/html-static#tailwind-css)
- [shadcn UI Manual Installation](https://ui.shadcn.com/docs/installation/manual)
- [Bun Installation](https://bun.com/docs/installation)

# License

This application is released under Apache 2.0 license and is copyright [Mark Wolfe](https://www.wolfe.id.au).