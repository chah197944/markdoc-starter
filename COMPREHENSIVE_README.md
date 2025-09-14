# Markdoc + Next.js Documentation Website

A comprehensive documentation website built with Markdoc and Next.js, featuring custom components, syntax highlighting, and a complete authoring framework.

## 📚 Documentation Overview

This project includes extensive documentation for all public APIs, functions, and components:

- **[API Documentation](./API_DOCUMENTATION.md)** - Complete API reference for all components and functions
- **[Component Examples](./COMPONENT_EXAMPLES.md)** - Detailed usage examples for all React components
- **[Markdoc Guide](./MARKDOC_GUIDE.md)** - Comprehensive guide to Markdoc configuration and usage
- **[Development Guide](./DEVELOPMENT_GUIDE.md)** - Developer workflow and best practices

## 🚀 Quick Start

### Prerequisites

- Node.js 16.0 or later
- npm or yarn package manager

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd documentation-website

# Install dependencies
npm install

# Start development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the website.

## 🏗️ Architecture

### Technology Stack

- **Next.js** - React framework for production
- **Markdoc** - Markdown-based authoring framework
- **TypeScript** - Type-safe JavaScript
- **Prism.js** - Syntax highlighting
- **Styled JSX** - CSS-in-JS styling

### Project Structure

```
├── components/          # React components
├── markdoc/            # Markdoc configuration
│   ├── functions.ts    # Custom functions
│   ├── nodes/          # Custom nodes
│   └── tags/           # Custom tags
├── pages/              # Next.js pages
├── public/             # Static assets
└── Configuration files
```

## 🧩 Components

### Core Components

| Component | Description | Props |
|-----------|-------------|-------|
| `Callout` | Highlighted information boxes | `title`, `children` |
| `CodeBlock` | Syntax-highlighted code blocks | `children`, `data-language` |
| `Heading` | Dynamic heading elements | `id`, `level`, `children`, `className` |
| `SideNav` | Sticky sidebar navigation | None (configured internally) |
| `TableOfContents` | Dynamic TOC from headings | `toc` |
| `TopNav` | Fixed top navigation bar | `children` |

### Usage Examples

```tsx
// Callout component
<Callout title="Important">
  This is important information.
</Callout>

// Code block with syntax highlighting
<CodeBlock data-language="javascript">
  const greeting = "Hello, World!";
  console.log(greeting);
</CodeBlock>

// Dynamic heading
<Heading level={2} id="getting-started">
  Getting Started
</Heading>
```

## 🔧 Markdoc Configuration

### Functions

| Function | Description | Parameters | Returns |
|----------|-------------|------------|---------|
| `includes` | Check if array contains value | `array`, `value` | `boolean` |
| `upper` | Convert string to uppercase | `string` | `string` |

### Tags

| Tag | Description | Attributes | Children |
|-----|-------------|------------|----------|
| `callout` | Highlighted information | `title` | `paragraph`, `tag`, `list` |

### Nodes

| Node | Description | Attributes | Features |
|------|-------------|------------|----------|
| `fence` | Code blocks | Standard fence attributes | Syntax highlighting |
| `heading` | Headings | `id`, `level`, `className` | Auto ID generation |

### Usage in Markdown

```markdown
# Main Title

{% callout title="Note" %}
This is a note callout.
{% /callout %}

## Code Example

```javascript
const message = "Hello, World!";
console.log(message);
```

## Conditional Content

{% if includes(features, "darkMode") %}
Dark mode is available!
{% endif %}
```

## 🎨 Styling

### CSS Variables

```css
:root {
  --top-nav-height: 60px;
  --border-color: #e5e7eb;
  --text-color: #1f2937;
  --background-color: #ffffff;
}
```

### Component Styling

All components use Styled JSX for scoped styling:

```tsx
<style jsx>
  {`
    .my-component {
      padding: 1rem;
      background: #f9fafb;
      border-radius: 8px;
    }
  `}
</style>
```

## 📖 Content Management

### Creating New Pages

1. Create a Markdown file in `pages/`:
```markdown
---
title: My New Page
description: Description of my page
---

# My New Page

Content goes here...
```

2. The page will be available at `/my-new-page`

### Adding Custom Components

1. Create component in `components/`:
```tsx
export function MyComponent({ title, children }) {
  return (
    <div className="my-component">
      <h3>{title}</h3>
      {children}
    </div>
  );
}
```

2. Export from `components/index.js`:
```javascript
export * from './MyComponent';
```

3. Create Markdoc tag in `markdoc/tags/`:
```typescript
export const myTag = {
  render: MyComponent,
  children: ['paragraph', 'tag'],
  attributes: {
    title: { type: String, required: true },
  },
};
```

## 🚀 Deployment

### Vercel (Recommended)

1. Connect repository to Vercel
2. Deploy automatically on push to main branch

### Netlify

1. Create `netlify.toml`:
```toml
[build]
  command = "npm run build"
  publish = ".next"
```

2. Connect repository and deploy

### Docker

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

## 🧪 Development

### Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run start    # Start production server
```

### Adding New Features

1. **Components**: Add to `components/` directory
2. **Markdoc Functions**: Add to `markdoc/functions.ts`
3. **Markdoc Tags**: Add to `markdoc/tags/`
4. **Markdoc Nodes**: Add to `markdoc/nodes/`

### Testing

```bash
# Run tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

## 📚 API Reference

### Component Props

#### Callout
```typescript
interface CalloutProps {
  title: string;
  children: React.ReactNode;
}
```

#### CodeBlock
```typescript
interface CodeBlockProps {
  children: string;
  'data-language': string;
}
```

#### Heading
```typescript
interface HeadingProps {
  id?: string;
  level?: number;
  children: React.ReactNode;
  className?: string;
}
```

#### TableOfContents
```typescript
interface TableOfContentsProps {
  toc: Array<{
    id: string;
    level: number;
    title: string;
  }>;
}
```

### Markdoc Functions

#### includes
```typescript
function includes(array: any[], value: any): boolean
```

#### upper
```typescript
function upper(string: string): string
```

## 🔍 Troubleshooting

### Common Issues

1. **Build Errors**: Clear `.next` directory and rebuild
2. **TypeScript Errors**: Run `npx tsc --noEmit`
3. **Styling Issues**: Check CSS specificity and Styled JSX syntax
4. **Markdoc Errors**: Validate configuration with `npx markdoc validate`

### Debug Mode

Enable debug mode in `next.config.js`:

```javascript
module.exports = withMarkdoc({
  markdoc: {
    debug: true,
  },
});
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Make your changes
4. Add tests if applicable
5. Commit your changes: `git commit -m "Add new feature"`
6. Push to the branch: `git push origin feature/new-feature`
7. Create a Pull Request

### Code Style

- Use Prettier for formatting
- Follow ESLint rules
- Add JSDoc comments for complex functions
- Write tests for new functionality

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/) - React framework
- [Markdoc](https://markdoc.io/) - Markdown authoring framework
- [Prism.js](https://prismjs.com/) - Syntax highlighting
- [Vercel](https://vercel.com/) - Deployment platform

## 📞 Support

- 📖 [Documentation](./API_DOCUMENTATION.md)
- 🐛 [Report Issues](https://github.com/your-repo/issues)
- 💬 [Discussions](https://github.com/your-repo/discussions)
- 📧 [Email Support](mailto:support@example.com)

---

**Built with ❤️ using Markdoc and Next.js**