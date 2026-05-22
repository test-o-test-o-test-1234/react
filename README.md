# React + Vite Project

A React application built with Vite, optimized for speed and performance. The project is configured to build to the `dist` directory.

## Features

- ⚡ **Vite** - Lightning-fast build tool
- ⚛️ **React** - UI library
- 📦 **Fast Refresh** - Instant updates during development
- 🎯 **Optimized Build** - Production-ready dist directory

## Available Scripts

### Development
```bash
npm run dev
```
Starts the development server at `http://localhost:5173/`

### Build
```bash
npm run build
```
Creates an optimized production build in the `dist` directory.

### Preview
```bash
npm run preview
```
Preview the production build locally.

### Lint
```bash
npm run lint
```
Run ESLint to check code quality.

## Project Structure

```
dist/              # Production build output (generated after npm run build)
public/            # Static assets
src/               # Source code
  App.jsx          # Main component
  index.css        # Global styles
  main.jsx         # Entry point
index.html         # HTML template
vite.config.js     # Vite configuration
package.json       # Project dependencies and scripts
```

## Built Output

The `dist` directory contains the optimized production build:
- `index.html` - Main HTML file
- `assets/` - Bundled CSS and JavaScript files
- All assets are minified and optimized for production

## Next Steps

1. Start developing: `npm run dev`
2. Make changes to files in `src/`
3. Build for production: `npm run build`
4. Deploy the `dist/` directory to your hosting provider
