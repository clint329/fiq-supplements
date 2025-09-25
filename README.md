# FIQ - Shopify Theme

A modern, customizable Shopify theme built for supplement and health product stores.

## Theme Information

- **Theme Name:** FIQ
- **Author:** Clint
- **Version:** 1.0.0
- **Documentation:** [GitHub Repository](https://github.com/clint329/fiq-supplements)
- **Support:** [GitHub Issues](https://github.com/clint329/fiq-supplements)

## Features

- 🎨 Customizable appearance with adjustable border radius and icon styles
- 📱 Responsive design optimized for all devices
- 🛒 Advanced cart functionality with recommendations
- 🔍 Predictive search capabilities
- 📰 Blog integration with comments and navigation
- 🖼️ Image galleries with zoom functionality
- 📧 Newsletter popup and subscription forms
- 🎯 Product recommendations and recently viewed products
- 💬 Customer testimonials section
- 📅 Timeline and FAQ sections
- 🎬 Video integration support
- 🏷️ Collection and product filtering
- 👤 Complete customer account management
- 🔐 Password protection support

## File Structure

```
├── assets/           # Theme assets (CSS, JS, images)
├── config/           # Theme configuration files
├── layout/           # Theme layout templates
├── locales/          # Translation files
├── sections/         # Reusable section templates
├── snippets/         # Reusable code snippets
└── templates/        # Page templates
```

## Installation

### Via Shopify Admin

1. Download the theme files as a ZIP
2. Go to your Shopify Admin → Online Store → Themes
3. Click "Upload theme" and select the ZIP file
4. Click "Publish" to make it live

### Via Shopify CLI (Development)

1. Install [Shopify CLI](https://shopify.dev/themes/tools/cli)
2. Clone this repository:
   ```bash
   git clone https://github.com/clint329/fiq-supplements.git
   cd fiq-supplements
   ```
3. Connect to your store:
   ```bash
   shopify theme dev
   ```

## Development

### Prerequisites

- [Shopify CLI 3.0+](https://shopify.dev/themes/tools/cli)
- Node.js (for asset compilation if needed)
- Git

### Local Development

1. **Start development server:**
   ```bash
   shopify theme dev
   ```

2. **Preview your changes:**
   The CLI will provide a preview URL where you can see your changes in real-time.

3. **Pull theme from store:**
   ```bash
   shopify theme pull
   ```

4. **Push changes to store:**
   ```bash
   shopify theme push
   ```

### Asset Management

- **CSS:** Main styles are in `assets/theme.css`
- **JavaScript:** Custom JS in `assets/custom.js` and `assets/theme.js`
- **Images:** Store theme images in the `assets/` folder
- **Vendor files:** Third-party libraries are minified and stored in `assets/vendor.min.js`

## Customization

### Theme Settings

The theme includes extensive customization options accessible through:
- Shopify Admin → Online Store → Themes → Customize

Key customization areas:
- **Appearance:** Border radius, icon thickness, spacing
- **Colors:** Brand colors, backgrounds, text colors
- **Typography:** Font selection and sizing
- **Layout:** Header, footer, and section arrangements
- **Product:** Display options, recommendations
- **Cart:** Behavior and styling options

### Adding New Sections

1. Create a new `.liquid` file in the `sections/` folder
2. Add the section to your theme's schema
3. Include the section in your templates or through the theme customizer

### Modifying Existing Sections

1. Locate the section file in `sections/`
2. Edit the Liquid, HTML, CSS, or JavaScript as needed
3. Test changes in development environment
4. Deploy to production

## Supported Languages

The theme includes translations for:
- Arabic (ar)
- German (de)
- English (en) - Default
- Spanish (es)
- Finnish (fi)
- French (fr)
- Italian (it)
- Japanese (ja)
- Norwegian Bokmål (nb)
- Polish (pl)
- Portuguese (Brazil) (pt-BR)
- Swedish (sv)

## Performance

- Optimized CSS and JavaScript loading
- Image lazy loading
- Minified vendor libraries
- Efficient Liquid template structure

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes and test thoroughly
4. Commit your changes: `git commit -am 'Add new feature'`
5. Push to the branch: `git push origin feature-name`
6. Submit a pull request

## Support

- **Documentation:** [GitHub Repository](https://github.com/clint329/fiq-supplements)
- **Issues:** [GitHub Issues](https://github.com/clint329/fiq-supplements/issues)
- **Shopify Theme Development:** [Shopify Dev Docs](https://shopify.dev/themes)

## License

This theme is proprietary. All rights reserved.

## Changelog

### v1.0.0
- Initial theme release
- Basic theme structure and functionality
- Responsive design implementation
- Multi-language support
- Core ecommerce features

---

Built with ❤️ by Clint for supplement and health product stores.
