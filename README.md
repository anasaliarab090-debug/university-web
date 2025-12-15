# East Africa University - Landing Page

A modern, responsive, and accessible landing page built with semantic HTML5 and CSS only (no JavaScript, no frameworks).

## Project Overview

This landing page is designed for East Africa University to attract prospective undergraduate and graduate students from East Africa and international applicants (ages 17–35).

## Features

- ✅ **Fully Responsive**: Mobile-first design with breakpoints at 768px (tablet) and 1024px (desktop)
- ✅ **Semantic HTML5**: Proper use of `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`
- ✅ **Accessible**: WCAG AA compliant with proper ARIA labels, keyboard navigation, and focus states
- ✅ **CSS-Only Navigation**: Mobile hamburger menu using pure CSS (no JavaScript)
- ✅ **Modern Design**: Clean, professional aesthetic with smooth transitions and hover effects
- ✅ **CSS Variables**: Easy theme customization through CSS custom properties
- ✅ **Dark Mode Support**: Automatic dark mode via `prefers-color-scheme` media query
- ✅ **Print Stylesheet**: Optimized layout for printing
- ✅ **Performance**: Optimized images with lazy loading

## File Structure

```
/project-root
├── index.html          # Main HTML file with semantic markup
├── styles.css          # Complete CSS with mobile-first responsive design
├── README.md           # This file
└── /assets             # Image assets folder
    ├── hero.jpg        # Hero section background
    ├── about-building.jpg
    ├── campus-students.jpg
    └── research-lab.jpg
```

## Sections Included

1. **Sticky Navigation** - Responsive header with mobile hamburger menu
2. **Hero Section** - Full-width background with CTA buttons and metric chips
3. **About Section** - Two-column layout with text and image
4. **Programs Section** - Grid of 6 program cards with icons
5. **Admissions Section** - CTA with accessible contact form
6. **Research & News** - Article previews with dates and excerpts
7. **Testimonials** - Student stories in card format
8. **Campus Gallery** - Responsive image grid
9. **Footer** - Contact info, quick links, and social media

## Customization Guide

### Changing Colors

All colors are defined as CSS variables in `styles.css` (lines 40-50). Modify these values to change the entire theme:

```css
:root {
  --primary: #003366; /* Deep navy - main brand color */
  --accent: #ffc20e; /* Gold - highlights and CTAs */
  --muted: #f5f7fa; /* Light gray - backgrounds */
  --text: #0b2340; /* Dark blue - body text */
  --text-light: #5a6c7d; /* Medium gray - secondary text */
  --white: #ffffff; /* Pure white */
}
```

### Changing Fonts

The page uses **Poppins** (Google Fonts) for headings and system fonts for body text. To change:

1. **Replace Google Font**: Update the `<link>` tag in `index.html` (line 11-13)
2. **Update CSS Variable**: Modify `--font-heading` in `styles.css` (line 53)

```css
--font-heading: "YourFont", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
```

### Replacing Images

All images are located in the `/assets` folder. To replace:

1. **Add your images** to the `/assets` folder
2. **Update image references** in `index.html`:
   - Hero background: Line 85 (or update CSS line 359)
   - About section: Line 118
   - News articles: Lines 292, 302, 312
   - Gallery: Lines 354-379

**Image Recommendations:**

- Hero: 1920x1080px (landscape, campus overview)
- About: 800x600px (building or students)
- News cards: 600x400px (research/campus activities)
- Gallery: 800x600px (various campus scenes)

**Alt Text**: Always update the `alt` attribute to describe your images for accessibility.

### Using Placeholder Images

If you don't have images yet, you can use Unsplash placeholders:

```html
<img
  src="https://source.unsplash.com/1920x1080/?university,campus"
  alt="Description"
/>
```

## Browser Support

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## Accessibility Features

- ✅ Semantic HTML5 elements
- ✅ ARIA labels and roles where appropriate
- ✅ Keyboard navigation support (Tab, Enter, Space)
- ✅ Focus visible outlines on all interactive elements
- ✅ Form labels properly associated with inputs
- ✅ Skip-to-main-content link for screen readers
- ✅ WCAG AA color contrast ratios
- ✅ Reduced motion support for users who prefer it
- ✅ High contrast mode support

## Form Validation

The contact form uses HTML5 validation:

- Required fields marked with `*`
- Email validation for email field
- All fields use proper `<label>` associations

## Performance Optimizations

- Lazy loading on images (`loading="lazy"`)
- CSS-only interactions (no JavaScript overhead)
- Optimized CSS with minimal specificity
- Mobile-first approach reduces unnecessary code

## Development Notes

- **No JavaScript**: All interactions use CSS only
- **Mobile-First**: Base styles for mobile, enhanced for larger screens
- **CSS Grid & Flexbox**: Modern layout techniques
- **8px Spacing Scale**: Consistent spacing throughout
- **Smooth Transitions**: 150ms-350ms for micro-interactions

## Testing Checklist

- [ ] Page loads correctly on mobile (320px-767px)
- [ ] Page loads correctly on tablet (768px-1023px)
- [ ] Page loads correctly on desktop (1024px+)
- [ ] Navigation links scroll to correct sections
- [ ] Mobile menu opens and closes properly
- [ ] Form validates required fields
- [ ] All images have descriptive alt text
- [ ] Keyboard navigation works (Tab through all interactive elements)
- [ ] Focus states are visible
- [ ] Color contrast passes WCAG AA
- [ ] Page prints correctly

## License

This project is created for East Africa University. All rights reserved.

## Credits

- **Design & Development**: Created as per project specifications
- **Fonts**: Poppins from Google Fonts
- **Icons**: Inline SVG icons (Feather Icons style)
- **Images**: Placeholder images (replace with actual university photos)

---

**Last Updated**: November 30, 2025
**Version**: 1.0.0
