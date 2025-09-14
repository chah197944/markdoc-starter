# API Documentation

This document provides comprehensive documentation for all public APIs, functions, and components in the Markdoc + Next.js documentation website.

## Table of Contents

1. [Project Overview](#project-overview)
2. [React Components](#react-components)
3. [Markdoc Functions](#markdoc-functions)
4. [Markdoc Nodes](#markdoc-nodes)
5. [Markdoc Tags](#markdoc-tags)
6. [Application Structure](#application-structure)
7. [Configuration](#configuration)
8. [Usage Examples](#usage-examples)

## Project Overview

This is a full-featured documentation website built with:
- **Next.js** - React framework for production
- **Markdoc** - Markdown-based authoring framework
- **TypeScript** - Type-safe JavaScript
- **Prism.js** - Syntax highlighting
- **Styled JSX** - CSS-in-JS styling

The project provides a complete documentation system with navigation, table of contents, code highlighting, and custom components.

## React Components

### Callout Component

A styled callout component for highlighting important information.

**Location:** `components/Callout.tsx`

**Props:**
- `title` (string, required): The title text displayed in bold
- `children` (ReactNode): The content to display below the title

**Usage:**
```tsx
import { Callout } from './components';

<Callout title="Important">
  This is an important message that needs attention.
</Callout>
```

**Styling:**
- Light blue background (`#f6f9fc`)
- Gray border (`#dce6e9`)
- Rounded corners (4px)
- Padding: 12px 16px
- Flex column layout

### CodeBlock Component

A syntax-highlighted code block component using Prism.js.

**Location:** `components/CodeBlock.tsx`

**Props:**
- `children` (string): The code content to display
- `data-language` (string): The programming language for syntax highlighting

**Usage:**
```tsx
import { CodeBlock } from './components';

<CodeBlock data-language="javascript">
  const greeting = "Hello, World!";
  console.log(greeting);
</CodeBlock>
```

**Features:**
- Automatic syntax highlighting on mount
- Accessible with `aria-live="polite"`
- Custom styling that overrides default Prism styles
- Rounded corners (4px)

### Heading Component

A flexible heading component that generates appropriate HTML heading elements.

**Location:** `components/Heading.tsx`

**Props:**
- `id` (string, optional): Custom ID for the heading
- `level` (number, optional, default: 1): Heading level (1-6)
- `children` (ReactNode): The heading text
- `className` (string, optional): Additional CSS classes

**Usage:**
```tsx
import { Heading } from './components';

<Heading level={2} id="getting-started" className="custom-heading">
  Getting Started
</Heading>
```

**Features:**
- Dynamic heading level generation
- ID support for anchor links
- CSS class merging
- Default level of 1 if not specified

### SideNav Component

A sticky sidebar navigation component.

**Location:** `components/SideNav.tsx`

**Props:** None (uses hardcoded navigation items)

**Features:**
- Sticky positioning
- Active link highlighting based on current route
- Responsive design
- Custom styling with CSS-in-JS

**Navigation Structure:**
```javascript
const items = [
  {
    title: 'Get started',
    links: [{href: '/docs', children: 'Overview'}],
  },
];
```

**Styling:**
- Fixed height: `calc(100vh - var(--top-nav-height))`
- Sticky positioning at top of viewport
- Right border for visual separation
- Hover and active states for links

### TableOfContents Component

A dynamic table of contents component that extracts headings from page content.

**Location:** `components/TableOfContents.tsx`

**Props:**
- `toc` (array): Array of heading objects with `id`, `level`, and `title` properties

**Usage:**
```tsx
import { TableOfContents } from './components';

const toc = [
  { id: 'introduction', level: 2, title: 'Introduction' },
  { id: 'getting-started', level: 2, title: 'Getting Started' },
  { id: 'installation', level: 3, title: 'Installation' }
];

<TableOfContents toc={toc} />
```

**Features:**
- Filters headings to levels 2 and 3 only
- Auto-hides if fewer than 2 headings
- Active link highlighting based on URL hash
- Indented styling for level 3 headings
- Sticky positioning

### TopNav Component

A fixed top navigation bar component.

**Location:** `components/TopNav.tsx`

**Props:**
- `children` (ReactNode): Navigation items to display

**Usage:**
```tsx
import { TopNav } from './components';

<TopNav>
  <Link href="/docs">Docs</Link>
  <Link href="/api">API</Link>
</TopNav>
```

**Features:**
- Fixed positioning at top of viewport
- Flexbox layout with space-between
- Home link always present
- Custom styling with CSS-in-JS

## Markdoc Functions

### includes Function

Checks if an array includes a specific value.

**Location:** `markdoc/functions.ts`

**Parameters:**
- `array` (array): The array to search in
- `value` (any): The value to search for

**Returns:** `boolean` - True if the array includes the value, false otherwise

**Usage in Markdoc:**
```markdown
{% if includes(users, "admin") %}
  You have admin privileges.
{% endif %}
```

**Example:**
```javascript
// In markdoc/functions.ts
export const includes = {
  transform(parameters) {
    const [array, value] = Object.values(parameters);
    return Array.isArray(array) ? array.includes(value) : false;
  },
};
```

### upper Function

Converts a string to uppercase.

**Location:** `markdoc/functions.ts`

**Parameters:**
- `string` (string): The string to convert to uppercase

**Returns:** `string` - The uppercase version of the input string

**Usage in Markdoc:**
```markdown
Welcome, {{ upper(username) }}!
```

**Example:**
```javascript
// In markdoc/functions.ts
export const upper = {
  transform(parameters) {
    const string = parameters[0];
    return typeof string === 'string' ? string.toUpperCase() : string;
  },
};
```

## Markdoc Nodes

### fence Node

Renders code blocks with syntax highlighting using the CodeBlock component.

**Location:** `markdoc/nodes/fence.markdoc.ts`

**Attributes:**
- Inherits all standard fence attributes from Markdoc

**Usage:**
```markdown
```javascript
const greeting = "Hello, World!";
console.log(greeting);
```
```

**Configuration:**
```typescript
export const fence = {
  render: CodeBlock,
  attributes: nodes.fence.attributes,
};
```

### heading Node

Renders headings with automatic ID generation and custom styling.

**Location:** `markdoc/nodes/heading.markdoc.ts`

**Attributes:**
- `id` (string, optional): Custom ID for the heading
- `level` (number, required, default: 1): Heading level (1-6)
- `className` (string, optional): Additional CSS classes

**Children:** `['inline']` - Supports inline content

**Usage:**
```markdown
# Main Heading
## Subheading with custom ID {#custom-id}
### Subheading with class {.custom-class}
```

**Features:**
- Automatic ID generation from heading text
- Custom ID support
- CSS class support
- Transforms children to inline content

**ID Generation Logic:**
```typescript
function generateID(children, attributes) {
  if (attributes.id && typeof attributes.id === 'string') {
    return attributes.id;
  }
  return children
    .filter((child) => typeof child === 'string')
    .join(' ')
    .replace(/[?]/g, '')
    .replace(/\s+/g, '-')
    .toLowerCase();
}
```

## Markdoc Tags

### callout Tag

Renders callout boxes for highlighting important information.

**Location:** `markdoc/tags/callout.markdoc.ts`

**Attributes:**
- `title` (string, optional): The title for the callout

**Children:** `['paragraph', 'tag', 'list']` - Supports paragraphs, other tags, and lists

**Usage:**
```markdown
{% callout title="Important" %}
This is an important message that needs attention.

- First point
- Second point
{% /callout %}
```

**Configuration:**
```typescript
export const callout = {
  render: Callout,
  children: ['paragraph', 'tag', 'list'],
  attributes: {
    title: {
      type: String,
    },
  },
};
```

## Application Structure

### Main Application Component

**Location:** `pages/_app.tsx`

**Purpose:** Root application component that provides layout and global functionality.

**Key Features:**
- Global head management with dynamic titles and descriptions
- Table of contents generation from page content
- Layout structure with TopNav, SideNav, and TableOfContents
- Prism.js integration for syntax highlighting
- Global CSS imports

**Props:**
- `Component` (React.ComponentType): The page component to render
- `pageProps` (object): Props for the page component

**Type Definitions:**
```typescript
export type MyAppProps = MarkdocNextJsPageProps
```

**Layout Structure:**
```tsx
<TopNav>
  <Link href="/docs">Docs</Link>
</TopNav>
<div className="page">
  <SideNav />
  <main className="flex column">
    <Component {...pageProps} />
  </main>
  <TableOfContents toc={toc} />
</div>
```

### Heading Collection Function

**Location:** `pages/_app.tsx`

**Function:** `collectHeadings(node, sections = [])`

**Purpose:** Recursively extracts heading information from Markdoc content for table of contents generation.

**Parameters:**
- `node` (object): The Markdoc node to process
- `sections` (array, optional): Array to collect headings into

**Returns:** Array of heading objects with `id`, `level`, and `title` properties

**Usage:**
```typescript
const toc = pageProps.markdoc?.content
  ? collectHeadings(pageProps.markdoc.content)
  : [];
```

## Configuration

### Next.js Configuration

**Location:** `next.config.js`

**Configuration:**
```javascript
const withMarkdoc = require('@markdoc/next.js');

module.exports = withMarkdoc({
  pageExtensions: ['js', 'jsx', 'ts', 'tsx', 'md', 'mdoc'],
});
```

**Features:**
- Markdoc integration with Next.js
- Support for multiple file extensions including Markdown
- Automatic page generation from Markdown files

### TypeScript Configuration

**Location:** `tsconfig.json`

**Key Settings:**
- Target: ES5
- JSX: preserve
- Strict mode: disabled
- Module resolution: node
- Includes: All TypeScript and TSX files

### Package Dependencies

**Production Dependencies:**
- `@markdoc/markdoc`: Latest - Core Markdoc functionality
- `@markdoc/next.js`: Latest - Next.js integration
- `next`: Latest - React framework
- `prismjs`: Latest - Syntax highlighting
- `react`: Latest - React library
- `react-dom`: Latest - React DOM

**Development Dependencies:**
- `@types/node`: Latest - Node.js type definitions
- `@types/react`: Latest - React type definitions
- `@types/react-dom`: Latest - React DOM type definitions
- `typescript`: Latest - TypeScript compiler

## Usage Examples

### Creating a New Documentation Page

1. Create a new Markdown file in the `pages/` directory:
```markdown
---
title: My New Page
description: Description of my new page
---

# My New Page

This is my new documentation page.

{% callout title="Note" %}
This is a note callout.
{% /callout %}

## Code Example

```javascript
function greet(name) {
  return `Hello, ${name}!`;
}
```
```

2. The page will automatically be available at `/my-new-page`

### Adding Custom Markdoc Functions

1. Add your function to `markdoc/functions.ts`:
```typescript
export const formatDate = {
  transform(parameters) {
    const date = new Date(parameters[0]);
    return date.toLocaleDateString();
  },
};
```

2. Use it in your Markdown:
```markdown
Published on {{ formatDate(publishDate) }}
```

### Adding Custom Markdoc Tags

1. Create a new tag file in `markdoc/tags/`:
```typescript
// markdoc/tags/warning.markdoc.ts
import { Warning } from '../../components';

export const warning = {
  render: Warning,
  children: ['paragraph', 'tag', 'list'],
  attributes: {
    severity: {
      type: String,
      default: 'medium',
    },
  },
};
```

2. Use it in your Markdown:
```markdown
{% warning severity="high" %}
This is a high severity warning.
{% /warning %}
```

### Customizing Navigation

1. Edit the `items` array in `components/SideNav.tsx`:
```typescript
const items = [
  {
    title: 'Getting Started',
    links: [
      { href: '/docs', children: 'Overview' },
      { href: '/docs/installation', children: 'Installation' }
    ],
  },
  {
    title: 'API Reference',
    links: [
      { href: '/docs/api', children: 'API Overview' },
      { href: '/docs/api/components', children: 'Components' }
    ],
  },
];
```

### Styling Components

All components use Styled JSX for styling. You can customize styles by modifying the `<style jsx>` blocks in each component:

```tsx
<style jsx>
  {`
    .my-component {
      background: #f0f0f0;
      padding: 1rem;
      border-radius: 8px;
    }
  `}
</style>
```

## Development

### Running the Development Server

```bash
npm run dev
# or
yarn dev
```

### Building for Production

```bash
npm run build
# or
yarn build
```

### Starting Production Server

```bash
npm start
# or
yarn start
```

## Deployment

The application can be deployed to any platform that supports Next.js:

- **Vercel** (recommended)
- **Netlify**
- **AWS Amplify**
- **Railway**
- **Heroku**

Simply connect your repository and deploy. The build process will automatically handle Markdoc compilation and Next.js optimization.