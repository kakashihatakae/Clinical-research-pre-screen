# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

- **Development server**: `npm run dev` - Starts Next.js development server with Turbopack bundler
- **Production build**: `npm run build` - Creates optimized production build with Turbopack
- **Start production**: `npm start` - Runs the production server

## Architecture Overview

This is a Next.js 15.5.2 application using the App Router architecture with the following stack:

- **Framework**: Next.js with App Router (src/app directory structure)
- **Styling**: Tailwind CSS v4 with PostCSS
- **TypeScript**: Full TypeScript setup with strict mode enabled
- **Fonts**: Geist Sans and Geist Mono fonts from next/font/google
- **Bundler**: Turbopack for faster development and builds

### Directory Structure

- `src/app/` - Next.js App Router pages and layouts
  - `layout.tsx` - Root layout with font configuration and global styles
  - `page.tsx` - Home page component
  - `globals.css` - Global CSS styles
- `public/` - Static assets (SVG icons for Next.js, Vercel, etc.)
- TypeScript path alias `@/*` maps to `./src/*`

### Key Configuration

- TypeScript target: ES2017 with strict mode
- Next.js uses incremental compilation and bundler module resolution
- PostCSS configured with Tailwind CSS plugin
- Development server runs on http://localhost:3000

This is a fresh Next.js project created with `create-next-app` - the current implementation is the default starter template.