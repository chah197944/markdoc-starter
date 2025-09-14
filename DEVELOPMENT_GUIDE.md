# Development Guide

This guide provides comprehensive information for developers working on the Markdoc + Next.js documentation website.

## Project Structure

```
/workspace
├── components/                 # React components
│   ├── Callout.tsx           # Callout component
│   ├── CodeBlock.tsx         # Code highlighting component
│   ├── Heading.tsx           # Dynamic heading component
│   ├── SideNav.tsx           # Sidebar navigation
│   ├── TableOfContents.tsx   # TOC component
│   ├── TopNav.tsx            # Top navigation bar
│   └── index.js              # Component exports
├── markdoc/                   # Markdoc configuration
│   ├── functions.ts          # Custom Markdoc functions
│   ├── nodes/                # Custom Markdoc nodes
│   │   ├── fence.markdoc.ts  # Code block node
│   │   ├── heading.markdoc.ts # Heading node
│   │   └── index.ts          # Node exports
│   └── tags/                 # Custom Markdoc tags
│       ├── callout.markdoc.ts # Callout tag
│       └── index.ts          # Tag exports
├── pages/                     # Next.js pages
│   ├── _app.tsx             # Root application component
│   ├── docs/                # Documentation pages
│   │   └── index.md         # Main docs page
│   └── index.md             # Home page
├── public/                   # Static assets
│   └── globals.css          # Global styles
├── next.config.js           # Next.js configuration
├── package.json             # Dependencies and scripts
├── tsconfig.json            # TypeScript configuration
└── README.md                # Project documentation
```

## Getting Started

### Prerequisites

- Node.js 16.0 or later
- npm or yarn package manager
- Basic knowledge of React and TypeScript

### Installation

1. **Clone the repository:**
```bash
git clone <repository-url>
cd documentation-website
```

2. **Install dependencies:**
```bash
npm install
# or
yarn install
```

3. **Start the development server:**
```bash
npm run dev
# or
yarn dev
```

4. **Open your browser:**
Navigate to [http://localhost:3000](http://localhost:3000)

## Development Workflow

### Adding New Components

1. **Create the component file:**
```bash
touch components/NewComponent.tsx
```

2. **Implement the component:**
```tsx
// components/NewComponent.tsx
import * as React from 'react';

interface NewComponentProps {
  title: string;
  children: React.ReactNode;
  className?: string;
}

export function NewComponent({ title, children, className }: NewComponentProps) {
  return (
    <div className={['new-component', className].filter(Boolean).join(' ')}>
      <h3>{title}</h3>
      <div className="content">
        {children}
      </div>
      <style jsx>
        {`
          .new-component {
            padding: 1rem;
            border: 1px solid #e5e7eb;
            border-radius: 8px;
            background: #f9fafb;
          }
          .content {
            margin-top: 0.5rem;
          }
        `}
      </style>
    </div>
  );
}
```

3. **Export from index.js:**
```javascript
// components/index.js
export * from './Callout';
export * from './CodeBlock';
export * from './Heading';
export * from './NewComponent'; // Add this line
export * from './SideNav';
export * from './TableOfContents';
export * from './TopNav';
```

4. **Add TypeScript types:**
```typescript
// types/components.ts
export interface NewComponentProps {
  title: string;
  children: React.ReactNode;
  className?: string;
}
```

### Adding New Markdoc Tags

1. **Create the tag file:**
```bash
touch markdoc/tags/new-tag.markdoc.ts
```

2. **Implement the tag:**
```typescript
// markdoc/tags/new-tag.markdoc.ts
import { NewComponent } from '../../components';

export const newTag = {
  render: NewComponent,
  children: ['paragraph', 'tag', 'list'],
  attributes: {
    title: {
      type: String,
      required: true,
    },
    variant: {
      type: String,
      default: 'default',
      matches: ['default', 'primary', 'secondary'],
    },
  },
};
```

3. **Export from index.ts:**
```typescript
// markdoc/tags/index.ts
export * from './callout.markdoc';
export * from './new-tag.markdoc'; // Add this line
```

4. **Use in Markdown:**
```markdown
{% newTag title="My New Tag" variant="primary" %}
This is the content of my new tag.
{% /newTag %}
```

### Adding New Markdoc Functions

1. **Add to functions.ts:**
```typescript
// markdoc/functions.ts
export const formatCurrency = {
  transform(parameters) {
    const [amount, currency = 'USD'] = Object.values(parameters);
    return new Intl.NumberFormat('en-US', {
      style: 'currency',
      currency: currency,
    }).format(amount);
  },
};

export const pluralize = {
  transform(parameters) {
    const [count, singular, plural] = Object.values(parameters);
    const num = Number(count) || 0;
    return num === 1 ? singular : plural;
  },
};
```

2. **Use in Markdown:**
```markdown
Price: {{ formatCurrency(99.99, "USD") }}
You have {{ count }} {{ pluralize(count, "item", "items") }}.
```

### Adding New Markdoc Nodes

1. **Create the node file:**
```bash
touch markdoc/nodes/image.markdoc.ts
```

2. **Implement the node:**
```typescript
// markdoc/nodes/image.markdoc.ts
import { nodes, Tag } from '@markdoc/markdoc';
import { CustomImage } from '../../components';

export const image = {
  render: CustomImage,
  attributes: {
    ...nodes.image.attributes,
    caption: { type: String },
    lazy: { type: Boolean, default: true },
    aspectRatio: { type: String },
  },
  transform(node, config) {
    const attributes = node.transformAttributes(config);
    const children = node.transformChildren(config);
    
    return new Tag(this.render, attributes, children);
  },
};
```

3. **Export from index.ts:**
```typescript
// markdoc/nodes/index.ts
export * from './fence.markdoc';
export * from './heading.markdoc';
export * from './image.markdoc'; // Add this line
```

## Styling Guidelines

### Using Styled JSX

All components use Styled JSX for component-scoped styling:

```tsx
export function MyComponent({ className, children }) {
  return (
    <div className={['my-component', className].filter(Boolean).join(' ')}>
      {children}
      <style jsx>
        {`
          .my-component {
            padding: 1rem;
            background: #f9fafb;
            border-radius: 8px;
          }
          
          .my-component :global(p) {
            margin: 0 0 1rem 0;
          }
          
          .my-component :global(p:last-child) {
            margin-bottom: 0;
          }
        `}
      </style>
    </div>
  );
}
```

### Global Styles

Global styles are defined in `public/globals.css`:

```css
:root {
  --top-nav-height: 60px;
  --border-color: #e5e7eb;
  --text-color: #1f2937;
  --background-color: #ffffff;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', sans-serif;
  color: var(--text-color);
  background-color: var(--background-color);
}
```

### CSS Variables

Use CSS variables for consistent theming:

```css
:root {
  --primary-color: #2563eb;
  --secondary-color: #64748b;
  --success-color: #059669;
  --warning-color: #d97706;
  --error-color: #dc2626;
  --border-radius: 4px;
  --spacing-unit: 1rem;
}
```

### Responsive Design

Use media queries for responsive design:

```tsx
<style jsx>
  {`
    .responsive-component {
      display: flex;
      gap: 1rem;
    }
    
    @media (max-width: 768px) {
      .responsive-component {
        flex-direction: column;
        gap: 0.5rem;
      }
    }
  `}
</style>
```

## TypeScript Configuration

### Component Props

Define proper TypeScript interfaces for all components:

```typescript
interface CalloutProps {
  title: string;
  children: React.ReactNode;
  variant?: 'info' | 'warning' | 'error' | 'success';
  className?: string;
}

export function Callout({ title, children, variant = 'info', className }: CalloutProps) {
  // Component implementation
}
```

### Generic Components

Use generics for reusable components:

```typescript
interface ListProps<T> {
  items: T[];
  renderItem: (item: T, index: number) => React.ReactNode;
  className?: string;
}

export function List<T>({ items, renderItem, className }: ListProps<T>) {
  return (
    <ul className={className}>
      {items.map((item, index) => (
        <li key={index}>
          {renderItem(item, index)}
        </li>
      ))}
    </ul>
  );
}
```

### Type Guards

Use type guards for runtime type checking:

```typescript
function isString(value: unknown): value is string {
  return typeof value === 'string';
}

function processValue(value: unknown) {
  if (isString(value)) {
    // TypeScript knows value is string here
    return value.toUpperCase();
  }
  return String(value);
}
```

## Testing

### Component Testing

Set up Jest and React Testing Library for component testing:

```bash
npm install --save-dev @testing-library/react @testing-library/jest-dom jest
```

```typescript
// __tests__/Callout.test.tsx
import { render, screen } from '@testing-library/react';
import { Callout } from '../components';

describe('Callout', () => {
  it('renders title and children', () => {
    render(
      <Callout title="Test Title">
        Test content
      </Callout>
    );
    
    expect(screen.getByText('Test Title')).toBeInTheDocument();
    expect(screen.getByText('Test content')).toBeInTheDocument();
  });
});
```

### Markdoc Testing

Test Markdoc functions and tags:

```typescript
// __tests__/markdoc/functions.test.ts
import { includes, upper } from '../markdoc/functions';

describe('Markdoc Functions', () => {
  describe('includes', () => {
    it('returns true when array contains value', () => {
      const result = includes.transform({ 0: [1, 2, 3], 1: 2 });
      expect(result).toBe(true);
    });
    
    it('returns false when array does not contain value', () => {
      const result = includes.transform({ 0: [1, 2, 3], 1: 4 });
      expect(result).toBe(false);
    });
  });
  
  describe('upper', () => {
    it('converts string to uppercase', () => {
      const result = upper.transform({ 0: 'hello world' });
      expect(result).toBe('HELLO WORLD');
    });
  });
});
```

## Performance Optimization

### Code Splitting

Use dynamic imports for large components:

```tsx
import dynamic from 'next/dynamic';

const HeavyComponent = dynamic(() => import('./HeavyComponent'), {
  loading: () => <div>Loading...</div>,
});

export function MyPage() {
  return (
    <div>
      <h1>My Page</h1>
      <HeavyComponent />
    </div>
  );
}
```

### Image Optimization

Use Next.js Image component for optimized images:

```tsx
import Image from 'next/image';

export function OptimizedImage({ src, alt, width, height }) {
  return (
    <Image
      src={src}
      alt={alt}
      width={width}
      height={height}
      placeholder="blur"
      blurDataURL="data:image/jpeg;base64,..."
    />
  );
}
```

### Bundle Analysis

Analyze your bundle size:

```bash
npm install --save-dev @next/bundle-analyzer
```

```javascript
// next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
});

module.exports = withBundleAnalyzer({
  // your config
});
```

## Deployment

### Vercel Deployment

1. **Connect your repository to Vercel**
2. **Configure build settings:**
   - Build Command: `npm run build`
   - Output Directory: `.next`
   - Install Command: `npm install`

3. **Environment variables:**
   - Add any required environment variables in Vercel dashboard

### Netlify Deployment

1. **Create `netlify.toml`:**
```toml
[build]
  command = "npm run build"
  publish = ".next"

[build.environment]
  NODE_VERSION = "18"
```

2. **Deploy:**
   - Connect repository to Netlify
   - Deploy automatically on push to main branch

### Docker Deployment

Create a `Dockerfile`:

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

EXPOSE 3000

CMD ["npm", "start"]
```

Build and run:

```bash
docker build -t documentation-website .
docker run -p 3000:3000 documentation-website
```

## Troubleshooting

### Common Issues

#### 1. Build Errors
```bash
# Clear Next.js cache
rm -rf .next
npm run build
```

#### 2. TypeScript Errors
```bash
# Check TypeScript configuration
npx tsc --noEmit
```

#### 3. Markdoc Compilation Errors
```bash
# Check Markdoc configuration
npx markdoc validate
```

#### 4. Styling Issues
- Check CSS specificity
- Verify Styled JSX syntax
- Ensure proper class name merging

### Debug Mode

Enable debug mode for detailed error messages:

```javascript
// next.config.js
module.exports = withMarkdoc({
  markdoc: {
    debug: true,
  },
});
```

### Performance Issues

1. **Check bundle size:**
```bash
npm run build
npm run analyze
```

2. **Profile components:**
```tsx
import { Profiler } from 'react';

function onRenderCallback(id, phase, actualDuration) {
  console.log('Component:', id, 'Phase:', phase, 'Duration:', actualDuration);
}

<Profiler id="MyComponent" onRender={onRenderCallback}>
  <MyComponent />
</Profiler>
```

## Contributing

### Code Style

- Use Prettier for code formatting
- Follow ESLint rules
- Use meaningful variable and function names
- Add JSDoc comments for complex functions

### Git Workflow

1. Create feature branch: `git checkout -b feature/new-feature`
2. Make changes and commit: `git commit -m "Add new feature"`
3. Push branch: `git push origin feature/new-feature`
4. Create pull request

### Pull Request Guidelines

- Provide clear description of changes
- Include tests for new functionality
- Update documentation as needed
- Ensure all checks pass

## Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Markdoc Documentation](https://markdoc.io/docs)
- [React Documentation](https://reactjs.org/docs)
- [TypeScript Documentation](https://www.typescriptlang.org/docs)
- [Styled JSX Documentation](https://github.com/vercel/styled-jsx)