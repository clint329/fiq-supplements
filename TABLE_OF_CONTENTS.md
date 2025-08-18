# Table of Contents Feature for Main Page

## Overview
The main page section now includes an automatic table of contents generator that creates navigation links based on H4 headings in the page content.

## How it works

### 1. Enable the feature
In the Shopify admin, go to the page settings and check "Show table of content" option.

### 2. Automatic generation
When enabled, the system will:
- Scan the page content for H4 tags
- Extract the heading text
- Generate unique IDs for each heading
- Create a numbered table of contents with clickable links
- Add those IDs to the actual H4 headings for anchor navigation

### 3. Features
- **Automatic ID generation**: Each H4 heading gets a unique ID based on the heading text (using handleize filter)
- **Numbered list**: The table of contents shows as an ordered list
- **Clickable navigation**: Each item links directly to its corresponding heading
- **Responsive design**: Styled to work on all device sizes
- **Multilingual support**: The "Table of Contents" title is translatable

### 4. Styling
The table of contents includes:
- Background color and border for visual separation
- Hover effects on links
- Responsive padding and font sizes
- Professional numbering system

### 5. Technical implementation
- **Liquid templating**: Uses Liquid filters to parse HTML content
- **ID generation**: Uses the `handleize` filter to create URL-safe IDs
- **Content modification**: Dynamically adds IDs to existing H4 tags
- **Conditional rendering**: Only shows when there are multiple H4 headings

### 6. Language support
Currently supported languages for "Table of Contents":
- English: "Table of Contents"
- French: "Table des matières" 
- Spanish: "Tabla de contenidos"

### 7. Usage example
If your page content has:
```html
<H4>Introduction</H4>
<p>Some content...</p>
<H4>Features</H4>
<p>More content...</p>
<H4>Conclusion</H4>
<p>Final content...</p>
```

The system will generate:
1. Introduction
2. Features  
3. Conclusion

Each linked to `#introduction`, `#features`, and `#conclusion` respectively.
