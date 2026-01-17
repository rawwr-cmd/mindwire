# Copilot Instructions for Mindwire

Welcome to the Mindwire codebase! This document provides essential guidelines for AI coding agents to be productive in this project. Please follow these instructions to ensure consistency and alignment with the project's architecture and conventions.

## Project Overview

Mindwire is a Next.js application bootstrapped with `create-next-app`. It leverages modern web development practices and is optimized for performance and scalability. Key features include:

- **Framework**: Next.js for server-side rendering and static site generation.
- **Styling**: Global styles are defined in `src/app/globals.css`.
- **Entry Point**: The main entry point for the application is `src/app/page.tsx`.
- **Font Optimization**: Uses `next/font` to optimize and load the Geist font family.

## Developer Workflows

### Running the Development Server

To start the development server, use one of the following commands:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

The application will be available at [http://localhost:3000](http://localhost:3000).

### File Structure

- **Global Styles**: Defined in `src/app/globals.css`.
- **Layout**: Managed in `src/app/layout.tsx`.
- **Main Page**: The primary page logic resides in `src/app/page.tsx`.

### Deployment

The recommended deployment platform is [Vercel](https://vercel.com). Refer to the [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for details.

## Project-Specific Conventions

- **Component Organization**: Follow the Next.js `app` directory structure for organizing components.
- **Styling**: Use `globals.css` for global styles and inline styles or CSS modules for component-specific styles.
- **Font Usage**: Use the `next/font` package for font optimization.

## External Dependencies

- **Next.js**: Core framework for the application.
- **Vercel**: Deployment platform.

## Examples

### Adding a New Page

To add a new page, create a new file in the `src/app` directory. For example, to add an `about` page:

1. Create `src/app/about/page.tsx`.
2. Define the page component:

```tsx
export default function AboutPage() {
  return <h1>About Us</h1>;
}
```

### Modifying Global Styles

Edit `src/app/globals.css` to update global styles. For example, to change the body background color:

```css
body {
  background-color: #f0f0f0;
}
```

## Notes for AI Agents

- **Focus on Next.js conventions**: Ensure that any new components or pages align with the Next.js `app` directory structure.
- **Avoid introducing unnecessary dependencies**: Stick to the existing stack unless absolutely required.
- **Follow existing patterns**: Refer to `src/app/page.tsx` and `src/app/layout.tsx` for examples of component structure and styling.

For any questions or clarifications, consult the README or reach out to the project maintainers.