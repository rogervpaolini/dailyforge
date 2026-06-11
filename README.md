# Daily Forge - Website Files

## Overview

This is a complete, standalone website for Daily Forge featuring a blueprint-style technical design with neon blueprint lines, grid backgrounds, and technical font styling. All files are organized in a single folder with correct relative paths for easy deployment.

## File Structure

```
daily-forge-website/
├── index.html              # Home page with full article
├── about.html              # About page
├── contact.html            # Contact page with form
├── privacy-policy.html     # Privacy policy page
├── style.css               # All styling (blueprint design)
├── script.js               # JavaScript for interactivity
└── README.md               # This file
```

## Features

- **Blueprint-Style Design**: Technical aesthetic with grid backgrounds and neon lines
- **Neon Typography**: Cyan, blue, and green neon text effects
- **Technical Fonts**: Space Mono, IBM Plex Mono, and Courier Prime
- **Line-Drawing Hover Animation**: Navigation links animate with neon lines
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Contact Form**: Fully functional contact form with validation
- **SEO Optimized**: Proper meta tags and semantic HTML
- **Print Friendly**: Optimized for printing

## Pages Included

1. **index.html** - Home page with comprehensive article on cigar freshness
2. **about.html** - Information about Daily Forge services and expertise
3. **contact.html** - Contact form and multiple contact methods
4. **privacy-policy.html** - Privacy policy and data handling information

## How to Deploy

### Option 1: Direct Upload to Web Host
1. Upload all files to your web hosting provider's root directory
2. Ensure the folder structure is preserved
3. No build process or server configuration needed

### Option 2: GitHub Pages
1. Create a new GitHub repository
2. Upload all files to the repository
3. Enable GitHub Pages in repository settings
4. Your site will be live at `https://yourusername.github.io/repository-name`

### Option 3: Netlify
1. Connect your GitHub repository to Netlify
2. Netlify will automatically detect and deploy your site
3. Or drag and drop the folder directly into Netlify

### Option 4: Vercel
1. Import your GitHub repository to Vercel
2. Vercel will automatically deploy your site
3. Custom domain support available

### Option 5: Local Testing
1. Open `index.html` in any modern web browser
2. All links and functionality will work locally
3. Use a local server for best results (e.g., Python: `python -m http.server 8000`)

## Customization

### Change Colors
Edit the CSS variables at the top of `style.css`:
```css
:root {
    --blueprint-bg: #0a1428;
    --neon-cyan: #00d9ff;
    --neon-blue: #0099ff;
    --neon-green: #00ff41;
    /* ... other colors ... */
}
```

### Change Fonts
Google Fonts are loaded in the HTML files. To change fonts:
1. Update the `<link>` tag in each HTML file
2. Update the `--font-*` variables in `style.css`

### Update Content
- Edit the article text in `index.html`
- Update page content in `about.html`, `contact.html`, `privacy-policy.html`
- All changes are immediately reflected when you refresh the page

### Add New Pages
1. Create a new `.html` file
2. Copy the structure from an existing page
3. Update the navigation links in all pages to include the new page

## Navigation Features

- **Sticky Navigation**: Fixed position navigation bar with neon styling
- **Line-Drawing Hover Animation**: Navigation links animate with neon lines on hover
- **Smooth Scroll**: Clicking navigation links smoothly scrolls to sections
- **Active Indicators**: Navigation links highlight when their section is in view
- **Responsive Design**: Navigation adapts to smaller screens

## Browser Compatibility

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- No external dependencies (except Google Fonts)
- Lightweight CSS and JavaScript
- Fast load times
- Optimized for Core Web Vitals

## SEO

- Semantic HTML structure
- Meta tags for social sharing
- Proper heading hierarchy
- Mobile-friendly design
- Fast page load times

## Support

For questions or issues with the website, contact:
- Email: info@dailyforge.com
- Phone: +1 (555) 123-4567
- Location: Davie, Florida

## Legal

© 2026 Daily Forge. All rights reserved.

---

**Last Updated**: April 2026
**Version**: 1.0
**Theme**: Blueprint-Style Technical Design with Neon Lines and Grid Background
