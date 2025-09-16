# Writings.dev - A Modern Developer Blog

A clean, responsive blog template designed specifically for developers and technical writers. This project showcases a modern UI with a focus on readability and user experience.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Clean and professional interface with smooth animations
- **Article Cards**: Beautifully styled article previews with featured images
- **Category System**: Easy navigation through different programming topics
- **Pagination**: Simple and intuitive pagination controls
- **Sidebar**: Includes popular tags, newsletter signup, and recent posts
- **Accessibility**: Built with semantic HTML and proper ARIA attributes

## Project Structure

```
.
├── index.html          # Main HTML file containing the blog structure
├── styles.css          # All the styling for the blog
└── README.md           # This documentation file
```

## Technologies Used

- **HTML5**: Semantic markup for better accessibility and SEO
- **CSS3**: Modern layout techniques including CSS Grid and Flexbox
- **Font Awesome**: For clean and scalable icons
- **Google Fonts**: Using Inter font family for better typography

## Color Scheme

The blog uses a carefully selected color palette:

- Primary Color: `#2563eb` (Blue)
- Text Color: `#1f2937` (Dark Gray)
- Light Text: `#6b7280` (Gray)
- Background: `#f9fafb` (Light Gray)
- White: `#ffffff`

## Components

### Header
- Responsive navigation bar
- Logo
- Main navigation links
- Search and user profile buttons

### Hero Section
- Featured article with large title and excerpt
- Author information and publication date
- Category tag

### Articles Grid
- Responsive grid layout
- Hover effects on article cards
- Clean typography and spacing
- Article metadata (author, date, category)

### Sidebar
- Popular tags with hover effects
- Newsletter subscription form
- Recent posts list

### Footer
- Copyright information
- Additional links
- Social media icons

## Browser Support

The blog is tested and works on all modern browsers including:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Installation

1. Clone the repository:
   ```bash
   git clone [your-repository-url]
   ```

2. Open `index.html` in your preferred web browser

## Customization

### Changing Colors
All colors are defined as CSS variables in the `:root` selector in `styles.css`. You can easily change the color scheme by modifying these variables.

### Adding New Articles
To add a new article, simply duplicate one of the article card sections in `index.html` and update the content, image, and metadata.

### Custom Fonts
To change the font:
1. Update the `@import` URL in the CSS file
2. Modify the `font-family` property in the `body` selector

## Performance Optimizations

- Optimized images with proper dimensions
- Minimal JavaScript for better performance
- Efficient CSS with variables for easy theming
- Semantic HTML for better SEO and accessibility

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the [MIT License](LICENSE).

## Preview

![Writings.dev Preview](preview.png)
