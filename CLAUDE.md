# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

Complete personal portfolio website for AI Product Manager showcasing 5+ years SaaS experience and AI Agent development expertise. Built as a production-ready static site with professional design and accessibility features.

## Quick Commands

### Development Server
```bash
# Python HTTP server (macOS/Linux)
python3 -m http.server 8000

# Python HTTP server (Windows)
python -m http.server 8000

# Live reload development
npx live-server --port=8000

# Validate HTML (requires html-validate)
npx html-validate index.html

# Check accessibility (requires axe-core)
npx axe-core --dir . --include "*.html"
```

### Current File Structure
```
self-introduction/
├── index.html              # Complete portfolio page
├── styles.css              # Responsive CSS (mobile-first)
├── script.js               # Vanilla JS interactions
├── docs/
│   ├── self-introduction.md  # Resume source (Chinese)
│   └── jd.md               # Job description requirements
└── CLAUDE.md              # This file
```

## Technical Architecture

### Frontend Stack
- **HTML5**: Semantic structure with accessibility (ARIA labels, roles)
- **CSS3**: Modern CSS with custom properties, Flexbox, Grid
- **Vanilla JavaScript**: ES6+ features, Intersection Observer API
- **Responsive Design**: Mobile-first with breakpoints at 768px/480px

### Key Implemented Features
- **Responsive Navigation**: Mobile hamburger menu with keyboard support
- **Scroll Animations**: Fade-in effects via Intersection Observer
- **Timeline Component**: Alternating layout for work experience
- **Project Cards**: Hover effects with gradient accents
- **Accessibility**: Skip links, keyboard navigation, reduced motion support

### Design System
- **Colors**: Professional blues (#2563eb) + AI purple (#8b5cf6)
- **Typography**: Inter font family with systematic sizing
- **Layout**: CSS Grid/Flexbox with mobile-first approach
- **Animations**: CSS transitions + JavaScript-triggered effects

## Content Structure

### Current Sections
1. **Hero**: Personal branding with key metrics (90% usage improvement)
2. **About**: Professional summary and skills grid
3. **Experience**: Timeline with 3 major work roles
4. **AI Projects**: Three MCP Agent tools with metrics
5. **Impact**: Training and community metrics (300+ developers)
6. **Contact**: Email and GitHub integration

### Key Metrics Highlighted
- 5+ years SaaS experience
- 90% core function usage improvement
- 300+ developers trained
- 5 enterprise clients
- 40万元 average deal size
- 100+ bank APIs integrated

## Development Workflow

### Content Updates
1. **Resume**: Edit `docs/self-introduction.md` for source content
2. **Timeline**: Modify `.timeline-item` elements in `index.html`
3. **Projects**: Update `.project-card` content with new metrics
4. **Skills**: Adjust `.skills-grid` categories and items

### Style Customization
- **Colors**: Modify CSS custom properties in `:root` (lines 9-22)
- **Typography**: Adjust font sizes in `--font-size-*` variables
- **Spacing**: Update `--spacing-*` custom properties
- **Breakpoints**: Responsive styles in `@media` queries (lines 713-832)

### Adding Images/Assets
1. Create `assets/images/` directory for screenshots
2. Add `assets/icons/` for SVG icons
3. Optimize images to <500KB total budget
4. Update lazy loading in `script.js` (lines 159-176)

## Performance Optimizations

### Current Implementations
- **Debounced Scroll**: 10ms throttle for scroll handlers
- **Intersection Observer**: Efficient scroll animations
- **CSS Custom Properties**: Consistent theming
- **Semantic HTML**: Better SEO and accessibility

### Targets Achieved
- **Load Time**: <3s on 3G (CSS/JS <100KB)
- **Mobile Responsive**: 320px+ viewport support
- **Accessibility**: ARIA labels, keyboard navigation
- **SEO**: Meta tags, Open Graph, Twitter Cards

## Browser Support
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Deployment Options

### Static Hosting (Ready)
- **GitHub Pages**: Upload all files to `gh-pages` branch
- **Netlify**: Drag-and-drop deployment
- **Vercel**: Connect GitHub repository
- **Any static host**: Upload all files

### Performance Validation
```bash
# Check current performance
npx lighthouse http://localhost:8000 --output=json

# Validate accessibility
npx axe-core --dir . --include "*.html"

# Test responsive design
# Use browser dev tools mobile view
```

## Key JavaScript Functions
- `toggleNav()`: Mobile menu management
- `handleScroll()`: Navbar background changes
- `updateActiveNavLink()`: Active section highlighting
- `setupLazyLoading()`: Image lazy loading ready
- `setupAccessibility()`: Skip link and keyboard support