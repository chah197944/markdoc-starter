# Component Usage Examples

This document provides detailed usage examples for all React components in the documentation website.

## Callout Component Examples

### Basic Callout
```tsx
import { Callout } from './components';

<Callout title="Note">
  This is a basic callout with just a title and content.
</Callout>
```

### Callout with Multiple Paragraphs
```tsx
<Callout title="Important Information">
  <p>This is the first paragraph of important information.</p>
  <p>This is the second paragraph with additional details.</p>
</Callout>
```

### Callout with Lists
```tsx
<Callout title="Prerequisites">
  <p>Before you begin, make sure you have:</p>
  <ul>
    <li>Node.js installed</li>
    <li>npm or yarn package manager</li>
    <li>Basic knowledge of React</li>
  </ul>
</Callout>
```

### Callout in Markdoc
```markdown
{% callout title="Getting Started" %}
This callout is rendered using Markdoc syntax and will be converted to the Callout component.

You can include:
- Lists
- **Bold text**
- *Italic text*
- [Links](https://example.com)
{% /callout %}
```

## CodeBlock Component Examples

### JavaScript Code
```tsx
<CodeBlock data-language="javascript">
  function greetUser(name) {
    return `Hello, ${name}! Welcome to our documentation.`;
  }
  
  const user = "Developer";
  console.log(greetUser(user));
</CodeBlock>
```

### TypeScript Code
```tsx
<CodeBlock data-language="typescript">
  interface User {
    id: number;
    name: string;
    email: string;
  }
  
  const createUser = (userData: Partial<User>): User => {
    return {
      id: Math.random(),
      name: userData.name || 'Anonymous',
      email: userData.email || '',
    };
  };
</CodeBlock>
```

### Bash Commands
```tsx
<CodeBlock data-language="bash">
  # Install dependencies
  npm install
  
  # Run development server
  npm run dev
  
  # Build for production
  npm run build
</CodeBlock>
```

### JSON Configuration
```tsx
<CodeBlock data-language="json">
  {
    "name": "my-documentation-site",
    "version": "1.0.0",
    "scripts": {
      "dev": "next dev",
      "build": "next build",
      "start": "next start"
    },
    "dependencies": {
      "@markdoc/markdoc": "latest",
      "next": "latest"
    }
  }
</CodeBlock>
```

### CodeBlock in Markdoc
```markdown
```javascript
// This code block will be automatically highlighted
const config = {
  theme: 'dark',
  language: 'en'
};
```
```

## Heading Component Examples

### Basic Headings
```tsx
<Heading level={1}>Main Title</Heading>
<Heading level={2}>Section Title</Heading>
<Heading level={3}>Subsection Title</Heading>
<Heading level={4}>Sub-subsection Title</Heading>
```

### Headings with Custom IDs
```tsx
<Heading level={2} id="installation-guide">
  Installation Guide
</Heading>

<Heading level={3} id="prerequisites">
  Prerequisites
</Heading>
```

### Headings with CSS Classes
```tsx
<Heading level={2} className="custom-heading">
  Custom Styled Heading
</Heading>

<Heading level={3} className="highlighted-heading">
  Highlighted Heading
</Heading>
```

### Headings in Markdoc
```markdown
# Main Title
## Section Title {#custom-id}
### Subsection with Class {.custom-class}
#### Another Level
```

## SideNav Component Examples

### Basic Usage
```tsx
import { SideNav } from './components';

// The component uses hardcoded navigation items
<SideNav />
```

### Customizing Navigation Items
To customize the navigation, edit the `items` array in `components/SideNav.tsx`:

```typescript
const items = [
  {
    title: 'Getting Started',
    links: [
      { href: '/docs', children: 'Overview' },
      { href: '/docs/installation', children: 'Installation' },
      { href: '/docs/quick-start', children: 'Quick Start' }
    ],
  },
  {
    title: 'Components',
    links: [
      { href: '/docs/components/overview', children: 'Component Overview' },
      { href: '/docs/components/callout', children: 'Callout' },
      { href: '/docs/components/codeblock', children: 'CodeBlock' },
      { href: '/docs/components/heading', children: 'Heading' }
    ],
  },
  {
    title: 'API Reference',
    links: [
      { href: '/docs/api', children: 'API Overview' },
      { href: '/docs/api/functions', children: 'Functions' },
      { href: '/docs/api/nodes', children: 'Nodes' },
      { href: '/docs/api/tags', children: 'Tags' }
    ],
  },
];
```

## TableOfContents Component Examples

### Basic Usage
```tsx
import { TableOfContents } from './components';

const toc = [
  { id: 'introduction', level: 2, title: 'Introduction' },
  { id: 'getting-started', level: 2, title: 'Getting Started' },
  { id: 'installation', level: 3, title: 'Installation' },
  { id: 'configuration', level: 3, title: 'Configuration' },
  { id: 'advanced-usage', level: 2, title: 'Advanced Usage' },
  { id: 'customization', level: 3, title: 'Customization' },
  { id: 'deployment', level: 3, title: 'Deployment' }
];

<TableOfContents toc={toc} />
```

### Dynamic TOC Generation
The TOC is automatically generated from page content in `_app.tsx`:

```typescript
const toc = pageProps.markdoc?.content
  ? collectHeadings(pageProps.markdoc.content)
  : [];
```

### TOC with Different Heading Levels
```tsx
const complexToc = [
  { id: 'overview', level: 1, title: 'Overview' },
  { id: 'features', level: 2, title: 'Features' },
  { id: 'core-features', level: 3, title: 'Core Features' },
  { id: 'advanced-features', level: 3, title: 'Advanced Features' },
  { id: 'api', level: 2, title: 'API' },
  { id: 'components', level: 3, title: 'Components' },
  { id: 'functions', level: 3, title: 'Functions' },
  { id: 'examples', level: 2, title: 'Examples' }
];

<TableOfContents toc={complexToc} />
```

## TopNav Component Examples

### Basic Usage
```tsx
import { TopNav } from './components';

<TopNav>
  <Link href="/docs">Documentation</Link>
  <Link href="/api">API</Link>
  <Link href="/examples">Examples</Link>
</TopNav>
```

### With Multiple Navigation Items
```tsx
<TopNav>
  <div>
    <Link href="/docs">Docs</Link>
    <Link href="/tutorials">Tutorials</Link>
    <Link href="/api">API</Link>
  </div>
  <div>
    <Link href="/login">Login</Link>
    <Link href="/signup">Sign Up</Link>
  </div>
</TopNav>
```

### With External Links
```tsx
<TopNav>
  <Link href="/">Home</Link>
  <div>
    <Link href="/docs">Documentation</Link>
    <a href="https://github.com/your-repo" target="_blank" rel="noopener noreferrer">
      GitHub
    </a>
    <a href="https://discord.gg/your-server" target="_blank" rel="noopener noreferrer">
      Discord
    </a>
  </div>
</TopNav>
```

## Component Composition Examples

### Complete Page Layout
```tsx
import React from 'react';
import { TopNav, SideNav, TableOfContents } from './components';

function DocumentationPage({ toc, children }) {
  return (
    <>
      <TopNav>
        <Link href="/docs">Documentation</Link>
        <Link href="/api">API</Link>
      </TopNav>
      <div className="page">
        <SideNav />
        <main className="flex column">
          {children}
        </main>
        <TableOfContents toc={toc} />
      </div>
    </>
  );
}
```

### Custom Page with Components
```tsx
import React from 'react';
import { Callout, CodeBlock, Heading } from './components';

function CustomPage() {
  return (
    <div>
      <Heading level={1}>Custom Page</Heading>
      
      <Callout title="Welcome">
        This is a custom page using our documentation components.
      </Callout>
      
      <Heading level={2}>Code Example</Heading>
      <CodeBlock data-language="javascript">
        const message = "Hello from custom page!";
        console.log(message);
      </CodeBlock>
      
      <Heading level={2}>Next Steps</Heading>
      <p>Continue reading to learn more about our components.</p>
    </div>
  );
}
```

## Styling Examples

### Custom CSS Classes
```tsx
<Heading level={2} className="custom-heading">
  Custom Styled Heading
</Heading>

<style jsx>{`
  .custom-heading {
    color: #2563eb;
    border-bottom: 2px solid #e5e7eb;
    padding-bottom: 0.5rem;
  }
`}</style>
```

### Component-Specific Styling
```tsx
<div className="custom-callout-wrapper">
  <Callout title="Custom Styled Callout">
    This callout has custom styling applied to its wrapper.
  </Callout>
</div>

<style jsx>{`
  .custom-callout-wrapper :global(.callout) {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  }
`}</style>
```

### Responsive Design
```tsx
<div className="responsive-layout">
  <SideNav />
  <main>
    <Heading level={1}>Responsive Content</Heading>
    <p>This content adapts to different screen sizes.</p>
  </main>
  <TableOfContents toc={toc} />
</div>

<style jsx>{`
  .responsive-layout {
    display: flex;
    gap: 1rem;
  }
  
  @media (max-width: 768px) {
    .responsive-layout {
      flex-direction: column;
    }
  }
`}</style>
```