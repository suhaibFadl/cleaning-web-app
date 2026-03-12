# Cleaning Materials Web App

A modern, responsive static website for a cleaning materials business with multi-language support.

## Features

- 🌍 **Multi-language Support**: English, Arabic, French, and Spanish
- 📱 **Fully Responsive**: Works on all devices (mobile, tablet, desktop)
- 🎨 **Modern UI**: Built with Tailwind CSS
- 🖼️ **Product Gallery**: Interactive image gallery with lightbox
- 🎥 **Video Integration**: Embedded product videos
- 🔗 **Social Media Links**: Easy access to social platforms
- ♿ **RTL Support**: Proper right-to-left layout for Arabic

## Technologies

- HTML5
- Tailwind CSS (via CDN)
- JavaScript (Vanilla)
- Font Awesome Icons

## Deployment

This site is deployed on GitHub Pages. To deploy:

1. Push this repository to GitHub
2. Go to Settings > Pages
3. Select the branch (usually `main` or `master`)
4. Select the folder (usually `/root`)
5. Your site will be live at `https://yourusername.github.io/cleaning-web-app`

## Local Development

Simply open `index.html` in your browser or use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (http-server)
npx http-server

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000`

## Customization

- Update translations in the `translations` object in `index.html`
- Replace placeholder images with your product photos
- Update contact information and social media links
- Modify colors and styling in the Tailwind classes

## License

MIT License
