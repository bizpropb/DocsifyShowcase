# Sample Page 2: Advanced Features

This page shows more advanced Docsify features and real-world examples.

## Active Plugins on This Page

This site demonstrates several Docsify plugins:

- **Search Plugin** - Try the search bar at the top
- **Emoji Plugin** - Renders emoji shortcodes like :rocket: :fire: :tada:
- **Copy Code Button** - Hover over any code block to see the copy button
- **Syntax Highlighting** - Prism provides colorful code highlighting
- **Pagination** - Previous/Next navigation at the bottom of pages
- **Tabs Plugin** - Create tabbed content (see [Interactive Elements](#interactive-elements))
- **Zoom Image** - Click images to view them full size (see [Image Zoom Plugin](#image-zoom-plugin))
- **Progress Bar** - The loading bar you see when navigating pages
- **Mermaid** - Render diagrams (see [Mermaid Diagrams](#mermaid-diagrams))
- **KaTeX** - Render math equations (see [Math Equations](#math-equations))
- **Flexible Alerts** - Styled alert boxes (see below)

## Alerts and Notices

Docsify supports special alert syntax:

> [!NOTE]
> This is a note - useful for highlighting important information.

> [!TIP]
> Pro tip: Use the search bar to quickly find what you need!

> [!WARNING]
> Warning: Make sure you include the `.nojekyll` file when deploying to GitHub Pages.

> [!DANGER]
> Danger: Never commit API keys or secrets to your repository!

## Collapsible Sections

<details>
<summary>Click to expand: What is Docsify?</summary>

Docsify is a documentation site generator that works entirely in the browser. Unlike static site generators like Jekyll or Hugo, Docsify:

- Doesn't require a build step
- Loads markdown files dynamically
- Renders content on the fly
- Makes updates instant

</details>

<details>
<summary>Click to expand: Installation Options</summary>

You have multiple options for installation:

1. **No installation** - Just create `index.html` with CDN links
2. **CLI tool** - `npm install docsify-cli -g`
3. **Manual setup** - Copy files from template

Choose the one that fits your workflow!

</details>

## Embedded Content

### YouTube Video

<iframe width="560" height="315" src="https://www.youtube.com/embed/dQw4w9WgXcQ" frameborder="0" allowfullscreen></iframe>

### Interactive Code Demo

<iframe height="300" style="width: 100%; border: 1px solid #4a5568; border-radius: 8px;" scrolling="no" title="CSS Animation Demo" src="https://codepen.io/team/codepen/embed/preview/PNaGbb?default-tab=result&editable=true&theme-id=dark" frameborder="no" loading="lazy" allowtransparency="true" allowfullscreen="true">
  See the Pen <a href="https://codepen.io/team/codepen/pen/PNaGbb">CSS Animation Demo</a> on CodePen.
</iframe>

> **Note:** This is an embedded CodePen demo. You can also link to external code examples or embed JSFiddle, StackBlitz, or other code playground embeds.

## Image Zoom Plugin

The zoom image plugin allows you to click on any image to view it in full size. Try clicking on the Docsify logo below:

![Docsify Logo](https://docsify.js.org/_media/icon.svg ':size=200')

> :bulb: **Tip:** Click on the image above to see the zoom effect! This works with all images in your documentation.

You can also use custom image sizes with the `:size` syntax:

- Small: `![Image](url ':size=100')`
- Medium: `![Image](url ':size=300')`
- Large: `![Image](url ':size=600')`
- Width x Height: `![Image](url ':size=300x200')`

## Syntax Highlighting Examples

### JSON

```json
{
  "name": "docsify-sample",
  "version": "1.0.0",
  "description": "A sample Docsify documentation site",
  "scripts": {
    "serve": "docsify serve docs"
  }
}
```

### YAML

```yaml
name: Deploy Docs
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Deploy to GitHub Pages
        run: echo "Deploying..."
```

### SQL

```sql
SELECT users.name, COUNT(orders.id) as order_count
FROM users
LEFT JOIN orders ON users.id = orders.user_id
WHERE users.created_at > '2024-01-01'
GROUP BY users.id
ORDER BY order_count DESC
LIMIT 10;
```

### CSS

```css
:root {
  --primary-color: #3498db;
  --secondary-color: #2ecc71;
  --background: #f8f9fa;
}

.custom-button {
  background: var(--primary-color);
  color: white;
  padding: 12px 24px;
  border-radius: 8px;
  border: none;
  cursor: pointer;
  transition: all 0.3s ease;
}

.custom-button:hover {
  background: var(--secondary-color);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}
```

## Mermaid Diagrams

If you add the Mermaid plugin, you can create diagrams:

```mermaid
graph LR
    A[User] --> B[Create Markdown]
    B --> C[Push to GitHub]
    C --> D[GitHub Pages]
    D --> E[Live Site]
```

```mermaid
sequenceDiagram
    Browser->>Docsify: Load index.html
    Docsify->>Server: Request README.md
    Server-->>Docsify: Return markdown
    Docsify->>Browser: Render HTML
```

## Math Equations

With the MathJax plugin, you can render equations:

Inline equation: $E = mc^2$

Block equation:

$$
\frac{d}{dx}\left( \int_{0}^{x} f(u)\,du\right)=f(x)
$$

## Complex Table

| Language | Paradigm | Typed | Use Case | Popularity |
|----------|----------|-------|----------|------------|
| JavaScript | Multi-paradigm | Dynamic | Web dev | ⭐⭐⭐⭐⭐ |
| Python | Multi-paradigm | Dynamic | Data science, AI | ⭐⭐⭐⭐⭐ |
| TypeScript | Multi-paradigm | Static | Large web apps | ⭐⭐⭐⭐ |
| Rust | Systems | Static | Performance-critical | ⭐⭐⭐ |
| Go | Procedural | Static | Backend services | ⭐⭐⭐⭐ |

## Real-World API Documentation Example

### Authentication Endpoint

**POST** `/api/auth/login`

Authenticate a user and receive an access token.

#### Request Body

```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": "123",
      "email": "user@example.com",
      "name": "John Doe"
    }
  }
}
```

#### Error Response (401 Unauthorized)

```json
{
  "success": false,
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "Email or password is incorrect"
  }
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"securePassword123"}'
```

## Multi-Column Layout

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 20px;">
  <div style="border: 1px solid #ddd; padding: 15px; border-radius: 8px;">
    <h3>Column 1</h3>
    <p>This is the first column with some content.</p>
    <ul>
      <li>Point A</li>
      <li>Point B</li>
    </ul>
  </div>
  <div style="border: 1px solid #ddd; padding: 15px; border-radius: 8px;">
    <h3>Column 2</h3>
    <p>This is the second column with different content.</p>
    <ul>
      <li>Point X</li>
      <li>Point Y</li>
    </ul>
  </div>
</div>

## Interactive Elements

### Tabs (with plugin)

If you add the tabs plugin, you can create tabbed content like this:

<!-- tabs:start -->

#### **JavaScript**

```javascript
console.log('Hello from JavaScript!');
```

#### **Python**

```python
print('Hello from Python!')
```

#### **Ruby**

```ruby
puts 'Hello from Ruby!'
```

<!-- tabs:end -->

## Next Steps

- Go back to [Sample Page 1](examples/sample1.md)
- Check out the [FAQ](../faq.md)
- Return to [Home](/)
