# Markdoc Configuration Guide

This document provides comprehensive guidance on configuring and using Markdoc in your documentation website.

## Overview

Markdoc is a Markdown-based authoring framework that allows you to extend Markdown with custom tags, functions, and nodes. This project uses Markdoc to create a powerful documentation system with custom components and functionality.

## Functions

### Available Functions

#### includes Function
Checks if an array contains a specific value.

**Usage:**
```markdown
{% if includes(permissions, "admin") %}
  You have admin access.
{% endif %}
```

**Parameters:**
- `array` (array): The array to search in
- `value` (any): The value to search for

**Returns:** `boolean`

**Examples:**
```markdown
<!-- Check if user has specific role -->
{% if includes(userRoles, "editor") %}
  You can edit this content.
{% endif %}

<!-- Check if feature is enabled -->
{% if includes(enabledFeatures, "darkMode") %}
  Dark mode is available.
{% endif %}
```

#### upper Function
Converts a string to uppercase.

**Usage:**
```markdown
Welcome, {{ upper(username) }}!
```

**Parameters:**
- `string` (string): The string to convert

**Returns:** `string`

**Examples:**
```markdown
<!-- Display username in uppercase -->
Hello {{ upper(user.name) }}!

<!-- Convert status to uppercase -->
Status: {{ upper(status) }}
```

### Creating Custom Functions

To add new functions, edit `markdoc/functions.ts`:

```typescript
export const formatDate = {
  transform(parameters) {
    const date = new Date(parameters[0]);
    const options = parameters[1] || { year: 'numeric', month: 'long', day: 'numeric' };
    return date.toLocaleDateString('en-US', options);
  },
};

export const truncate = {
  transform(parameters) {
    const [text, length] = Object.values(parameters);
    const maxLength = length || 100;
    return typeof text === 'string' && text.length > maxLength
      ? text.substring(0, maxLength) + '...'
      : text;
  },
};
```

**Usage:**
```markdown
Published on {{ formatDate(post.date) }}
Summary: {{ truncate(post.content, 150) }}
```

## Nodes

### Available Nodes

#### fence Node
Renders code blocks with syntax highlighting.

**Usage:**
```markdown
```javascript
const greeting = "Hello, World!";
console.log(greeting);
```
```

**Features:**
- Automatic syntax highlighting
- Language detection
- Custom styling
- Accessibility support

#### heading Node
Renders headings with automatic ID generation.

**Usage:**
```markdown
# Main Title
## Section Title {#custom-id}
### Subsection with Class {.custom-class}
```

**Attributes:**
- `id` (string, optional): Custom ID for the heading
- `level` (number, required, default: 1): Heading level (1-6)
- `className` (string, optional): Additional CSS classes

**Features:**
- Automatic ID generation from text content
- Support for custom IDs
- CSS class support
- Table of contents integration

### Creating Custom Nodes

To add new nodes, create a file in `markdoc/nodes/`:

```typescript
// markdoc/nodes/image.markdoc.ts
import { nodes } from '@markdoc/markdoc';
import { CustomImage } from '../../components';

export const image = {
  render: CustomImage,
  attributes: {
    ...nodes.image.attributes,
    caption: { type: String },
    lazy: { type: Boolean, default: true },
  },
  transform(node, config) {
    const attributes = node.transformAttributes(config);
    const children = node.transformChildren(config);
    
    return new Tag(this.render, attributes, children);
  },
};
```

## Tags

### Available Tags

#### callout Tag
Renders callout boxes for highlighting information.

**Usage:**
```markdown
{% callout title="Important" %}
This is important information that needs attention.
{% /callout %}
```

**Attributes:**
- `title` (string, optional): The title for the callout

**Children:** `['paragraph', 'tag', 'list']`

**Examples:**
```markdown
<!-- Basic callout -->
{% callout %}
This is a basic callout without a title.
{% /callout %}

<!-- Callout with title -->
{% callout title="Note" %}
This is a note callout with a title.
{% /callout %}

<!-- Callout with complex content -->
{% callout title="Prerequisites" %}
Before you begin, make sure you have:

- Node.js installed
- npm or yarn package manager
- Basic knowledge of React

**Important:** This is required for all users.
{% /callout %}
```

### Creating Custom Tags

To add new tags, create a file in `markdoc/tags/`:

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
      matches: ['low', 'medium', 'high', 'critical'],
    },
    dismissible: {
      type: Boolean,
      default: false,
    },
  },
};
```

**Usage:**
```markdown
{% warning severity="high" dismissible=true %}
This is a high-severity warning that can be dismissed.
{% /warning %}
```

## Advanced Configuration

### Custom Markdoc Configuration

Create a `markdoc.config.js` file in your project root:

```javascript
const { nodes, Tag } = require('@markdoc/markdoc');

module.exports = {
  tags: {
    // Import your custom tags
    callout: require('./markdoc/tags/callout.markdoc'),
    warning: require('./markdoc/tags/warning.markdoc'),
  },
  nodes: {
    // Import your custom nodes
    fence: require('./markdoc/nodes/fence.markdoc'),
    heading: require('./markdoc/nodes/heading.markdoc'),
  },
  functions: {
    // Import your custom functions
    includes: require('./markdoc/functions').includes,
    upper: require('./markdoc/functions').upper,
    formatDate: require('./markdoc/functions').formatDate,
  },
  variables: {
    // Global variables available in all documents
    siteName: 'My Documentation',
    version: '1.0.0',
    lastUpdated: new Date().toISOString(),
  },
};
```

### Frontmatter Variables

Use frontmatter to define page-specific variables:

```markdown
---
title: Getting Started
description: Learn how to get started with our platform
version: 2.1.0
author: John Doe
tags: [tutorial, beginner, setup]
---

# {{ title }}

This guide will help you get started with version {{ version }}.
```

### Conditional Content

Use functions to show/hide content based on conditions:

```markdown
{% if includes(tags, "premium") %}
  {% callout title="Premium Feature" %}
  This feature is only available to premium users.
  {% /callout %}
{% endif %}

{% if version >= "2.0.0" %}
  ## New in Version 2.0
  This section only appears for version 2.0 and above.
{% endif %}
```

### Loops and Iteration

```markdown
## Available Features

{% for feature in features %}
### {{ feature.name }}
{{ feature.description }}

{% if feature.examples %}
**Examples:**
{% for example in feature.examples %}
- {{ example }}
{% endfor %}
{% endif %}

{% endfor %}
```

## Best Practices

### 1. Consistent Tag Usage
Use tags consistently throughout your documentation:

```markdown
<!-- Good: Consistent callout usage -->
{% callout title="Note" %}
This is a note.
{% /callout %}

{% callout title="Warning" %}
This is a warning.
{% /callout %}

<!-- Avoid: Inconsistent formatting -->
> This is a note.

{% callout %}
This is a warning.
{% /callout %}
```

### 2. Meaningful IDs
Use descriptive IDs for headings:

```markdown
<!-- Good: Descriptive IDs -->
## Installation Guide {#installation-guide}
### Prerequisites {#prerequisites}
### Step-by-Step Instructions {#step-by-step-instructions}

<!-- Avoid: Generic IDs -->
## Installation {#section1}
### Prerequisites {#section2}
```

### 3. Proper Code Block Usage
Always specify the language for code blocks:

```markdown
<!-- Good: Language specified -->
```javascript
const greeting = "Hello, World!";
```

<!-- Avoid: No language specified -->
```
const greeting = "Hello, World!";
```
```

### 4. Accessible Content
Ensure your content is accessible:

```markdown
<!-- Good: Descriptive callout titles -->
{% callout title="Security Notice" %}
Important security information.
{% /callout %}

<!-- Good: Clear heading hierarchy -->
# Main Title
## Section Title
### Subsection Title
```

### 5. Performance Considerations
- Use lazy loading for images when possible
- Minimize the use of complex functions in loops
- Cache expensive computations

```markdown
<!-- Good: Efficient function usage -->
{% set processedData = expensiveFunction(data) %}
{% for item in processedData %}
  {{ item.name }}
{% endfor %}

<!-- Avoid: Expensive function in loop -->
{% for item in data %}
  {{ expensiveFunction(item) }}
{% endfor %}
```

## Troubleshooting

### Common Issues

#### 1. Functions Not Working
Ensure functions are properly exported and imported:

```typescript
// markdoc/functions.ts
export const myFunction = {
  transform(parameters) {
    // Implementation
  },
};
```

#### 2. Tags Not Rendering
Check that tags are properly configured:

```typescript
// markdoc/tags/my-tag.markdoc.ts
export const myTag = {
  render: MyComponent,
  children: ['paragraph', 'tag'],
  attributes: {
    title: { type: String },
  },
};
```

#### 3. Styling Issues
Ensure CSS classes are properly applied:

```tsx
// components/MyComponent.tsx
export function MyComponent({ className, children }) {
  return (
    <div className={['my-component', className].filter(Boolean).join(' ')}>
      {children}
    </div>
  );
}
```

### Debug Mode

Enable debug mode to see detailed error messages:

```javascript
// next.config.js
const withMarkdoc = require('@markdoc/next.js');

module.exports = withMarkdoc({
  pageExtensions: ['js', 'jsx', 'ts', 'tsx', 'md', 'mdoc'],
  markdoc: {
    debug: true,
  },
});
```

## Migration Guide

### From Basic Markdown
If you're migrating from basic Markdown to Markdoc:

1. **Replace HTML with Tags:**
```markdown
<!-- Before -->
<div class="callout">
  <strong>Note:</strong> Important information.
</div>

<!-- After -->
{% callout title="Note" %}
Important information.
{% /callout %}
```

2. **Convert Code Blocks:**
```markdown
<!-- Before -->
<pre><code class="language-javascript">
const greeting = "Hello, World!";
</code></pre>

<!-- After -->
```javascript
const greeting = "Hello, World!";
```
```

3. **Use Functions for Dynamic Content:**
```markdown
<!-- Before -->
Last updated: 2024-01-15

<!-- After -->
Last updated: {{ formatDate(lastUpdated) }}
```

### From Other Documentation Systems
When migrating from other documentation systems:

1. **Convert Custom Components:**
   - Identify custom components in your current system
   - Create equivalent Markdoc tags
   - Map attributes and children appropriately

2. **Preserve Styling:**
   - Extract CSS styles
   - Convert to Styled JSX or CSS modules
   - Test visual consistency

3. **Maintain Functionality:**
   - Identify dynamic content features
   - Create equivalent Markdoc functions
   - Test all interactive elements