# Oliver Weekes Portfolio - Enhanced Version

A modern, accessible portfolio website showcasing UX and Product Design work with advanced UI/UX features.

## 🚀 Features

### Modern UI/UX Enhancements

#### 1. **Smooth Animations & Transitions**
- AOS (Animate On Scroll) library for scroll-triggered animations
- Smooth fade-in, slide-up, and zoom effects
- Custom floating card animations on hero section
- Parallax scrolling effects
- Micro-interactions on hover states

#### 2. **Responsive Design**
- Mobile-first approach
- Breakpoints: 768px (tablet), 1024px (desktop), 1280px (large desktop)
- Flexible grid layouts (CSS Grid & Flexbox)
- Adaptive navigation (hamburger menu on mobile)
- Touch-friendly interactive elements

#### 3. **Accessibility Features**
- Semantic HTML5 markup (`<nav>`, `<main>`, `<article>`, `<section>`)
- ARIA labels and roles for screen readers
- Skip to main content link
- Keyboard navigation support (Tab, Escape keys)
- Focus visible indicators
- Sufficient color contrast ratios
- Alt text for images (when images added)

#### 4. **Interactive Elements**
- Custom cursor effect (desktop only)
- Smooth scroll navigation
- Dropdown menus with hover and click support
- Mobile menu with slide-in animation
- Back-to-top button with fade-in effect
- Animated counter for statistics
- Form validation with visual feedback

#### 5. **Performance Optimizations**
- CSS custom properties for maintainability
- Lazy loading for images
- Minimal external dependencies (only Google Fonts & AOS)
- Optimized animations using `transform` and `opacity`
- Backdrop filter for glassmorphism effects

#### 6. **Visual Design**
- Modern gradient backgrounds
- Glass morphism navigation bar
- Card-based layouts with elevation
- Consistent spacing using CSS variables
- Typography: Inter (body) + Playfair Display (headings)
- Professional color palette with primary (#6366f1), secondary (#ec4899), and accent colors

#### 7. **Micro-interactions**
- Button hover effects with lift animation
- Project card overlay on hover
- Link arrow expansion on hover
- Form input focus animations
- Navigation hide/show on scroll

## 📁 File Structure

```
oliverweekes/
├── index.html           # Homepage
├── about.html          # About page
├── contact.html        # Contact page
├── css/
│   └── styles.css      # Main stylesheet
├── js/
│   └── main.js         # JavaScript functionality
├── assets/
│   └── images/         # Images directory
├── projects/           # Project case studies
│   ├── justgo.html
│   ├── production-status.html
│   ├── catch.html
│   └── periscope-horizons.html
└── README.md           # This file
```

## 🎨 Design System

### Colors
- **Primary**: #6366f1 (Indigo)
- **Secondary**: #ec4899 (Pink)
- **Accent**: #f59e0b (Amber)
- **Text**: #111827 (Dark Gray)
- **Background**: #ffffff (White), #f9fafb (Light Gray)

### Typography
- **Headings**: Playfair Display (600, 700, 800)
- **Body**: Inter (300, 400, 500, 600, 700, 800)

### Spacing Scale
- xs: 0.5rem, sm: 1rem, md: 1.5rem, lg: 2rem, xl: 3rem, 2xl: 4rem, 3xl: 6rem

### Border Radius
- sm: 0.375rem, md: 0.5rem, lg: 0.75rem, xl: 1rem, full: 9999px

## 🌐 GitHub Pages Deployment

### Setup Instructions

1. **Create a GitHub repository** (if not already done)
2. **Enable GitHub Pages**:
   - Go to repository Settings
   - Navigate to "Pages" section
   - Select "main" branch as source
   - Choose root directory
   - Save

3. **Configure custom domain** (optional):
   - Add a CNAME file with your domain
   - Update DNS settings with your provider

### Deployment Checklist

- ✅ All HTML files use relative paths
- ✅ CDN libraries used (no build process required)
- ✅ Images referenced correctly
- ✅ No backend dependencies
- ✅ Cross-browser compatible

### Publishing

Simply push to the main branch:

```bash
git add .
git commit -m "Deploy portfolio"
git push origin main
```

Site will be live at: `https://[username].github.io/[repository-name]/`

## 📦 Dependencies

All dependencies are loaded via CDN:

- **Google Fonts**: Inter & Playfair Display
- **AOS (Animate On Scroll)**: v2.3.4

No build tools or package managers required!

## 🔧 Customization

### Updating Content
- Edit HTML files directly
- Update text, links, and metadata
- Add project images to `assets/images/`

### Styling Changes
- Modify CSS custom properties in `styles.css` (`:root` section)
- All colors, spacing, and fonts centralized
- Responsive breakpoints easily adjustable

### Adding Projects
1. Create new HTML file in `projects/` directory
2. Add navigation link in all pages
3. Use existing project template structure

## 🎯 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📱 Testing

Test the site on:
- Desktop (1920x1080, 1440x900)
- Tablet (768x1024)
- Mobile (375x667, 414x896)

## 🔍 SEO & Meta

Each page includes:
- Semantic HTML structure
- Meta descriptions
- Open Graph tags (can be added)
- Proper heading hierarchy
- Alt text for images

## ⚡ Performance

- Lighthouse score targets: 90+ across all metrics
- Lazy loading for images
- Minimal JavaScript
- Optimized CSS with modern properties
- No render-blocking resources

## 🚧 Future Enhancements

Potential additions:
- Blog section
- Case study templates
- Portfolio filtering
- Dark mode toggle
- More project pages
- Newsletter signup
- Social media integration

## 📝 License

© 2025 Oliver Weekes. All rights reserved.

## 📧 Contact

For questions or collaboration:
- Email: oliverweekes@hotmail.co.uk
- Singapore: +65 8776 9142
- UK: +44 7725 022180
