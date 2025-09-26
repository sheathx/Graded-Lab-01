# Web Programming Projects - Graded Lab 01

**Student:** Raheem Burgess
**ID:** 2205869
**Course:** Web Programming
**Academic Year:** 2025

## 📋 Project Overview

This repository contains three distinct web development projects created as part of Graded Lab 01. Each project demonstrates different aspects of modern web development, including responsive design, CSS Grid/Flexbox layouts, semantic HTML, and accessibility best practices.

## 🗂️ Project Structure

```
Graded Lab 01/
├── Personal Profile/           # Personal portfolio website
├── Travel/                     # Travel destination showcase
├── Cafe/                      # Local café business website
├── Compressed Submissions/    # Zipped project files
└── README.md                  # This documentation
```

## 🚀 Projects

### 1. Personal Profile Portfolio

**Path:** `Personal Profile/`  
**Live Demo:** Open `Personal Profile/Code/index.html` in your browser

A modern, dark-themed personal portfolio website showcasing professional information and projects.

**Features:**

- Responsive single-page design
- Dark theme with blue accent colors
- Interactive navigation with smooth scrolling
- Profile image with hover effects
- Project showcase section
- Contact information and social links

**Technologies Used:**

- HTML5 (Semantic elements)
- CSS3 (Custom properties, Grid, Flexbox)
- Modern CSS features (backdrop-filter, gradients)

**Key Highlights:**

- Fully responsive design (mobile-first approach)
- Accessibility features (ARIA labels, semantic markup)
- Modern CSS Grid layout
- Smooth hover animations and transitions

### 2. Blue Mountain Retreat - Travel Website

**Path:** `Travel/`  
**Live Demo:** Open `Travel/index.html` in your browser

A comprehensive travel destination website promoting Jamaica's Blue Mountains with rich content and interactive elements.

**Features:**

- Multi-section landing page design
- Hero section with call-to-action buttons
- Detailed attractions showcase with image galleries
- Interactive activities table with pricing
- Integrated Google Maps embed
- Contact information and emergency contacts
- Responsive grid layouts

**Technologies Used:**

- HTML5 (Semantic sections, tables, forms)
- CSS3 (CSS Grid, Flexbox, custom properties)
- Google Fonts (Instrument Sans, Instrument Serif)
- Embedded Google Maps

**Key Highlights:**

- Complex responsive layouts
- Data tables with accessibility features
- Print stylesheet optimization
- High contrast mode support
- Comprehensive tourism information architecture

### 3. Bean & Bloom Café

**Path:** `Cafe/`  
**Live Demo:** Open `Cafe/index.html` in your browser

A cozy neighborhood café website with a warm, inviting design inspired by modern café aesthetics.

**Features:**

- Fixed navigation with smooth scrolling
- Full-screen hero section with background imagery
- Interactive menu with dotted leaders
- Visual opening hours display with positioned badges
- Contact section with styled badges
- Location map integration

**Technologies Used:**

- HTML5 (Semantic structure, proper sectioning)
- CSS3 (Advanced positioning, transforms, overlays)
- Google Fonts (Inter, Playfair Display)
- CSS animations and hover effects

**Key Highlights:**

- Creative visual design with overlaid content
- Advanced CSS positioning techniques
- Interactive elements with hover states
- Mobile-responsive design patterns

## 🛠️ Technical Implementation

### HTML Structure

All projects follow semantic HTML5 standards:

- Proper document structure with `DOCTYPE html`
- Semantic sectioning elements (`header`, `nav`, `main`, `section`, `footer`)
- Accessibility features (ARIA labels, proper heading hierarchy)
- Meta tags for responsive design and SEO

### CSS Architecture

Consistent CSS methodology across all projects:

- **CSS Custom Properties** for consistent theming
- **Mobile-first responsive design** with media queries
- **Modern layout techniques** (CSS Grid and Flexbox)
- **BEM-inspired class naming** for maintainability
- **Performance optimizations** (efficient selectors, minimal reflow)

### Design Patterns

- **Component-based styling** for reusable elements
- **Utility classes** for common patterns
- **Progressive enhancement** approach
- **Graceful degradation** for older browsers

## 📱 Responsive Design

All projects implement comprehensive responsive design:

- **Mobile First:** Base styles target mobile devices
- **Breakpoints:**
  - Small: `480px`
  - Medium: `768px`
  - Large: `992px`
  - Extra Large: `1200px`
- **Flexible layouts** using relative units (rem, em, %)
- **Responsive images** with `max-width: 100%`
- **Touch-friendly interfaces** on mobile devices

## ♿ Accessibility Features

### Implemented Accessibility Standards:

- **WCAG 2.1 AA compliance** considerations
- **Semantic HTML** structure for screen readers
- **Keyboard navigation** support
- **Focus indicators** for interactive elements
- **Alt text** for all meaningful images
- **Color contrast** meeting accessibility standards
- **Reduced motion** support with `prefers-reduced-motion`
- **High contrast mode** compatibility

### Specific Implementations:

- ARIA labels for complex UI elements
- Skip links for keyboard navigation
- Proper heading hierarchy (h1-h6)
- Form labels and descriptions
- Semantic table structures with proper headers

## 🔧 Browser Compatibility

**Supported Browsers:**

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

**Progressive Enhancement:**

- Fallbacks for CSS Grid (Flexbox)
- Fallbacks for custom properties
- Graceful degradation for advanced CSS features

## 📦 File Organization

### Standard Structure Per Project:

```
Project/
├── index.html              # Main HTML file
├── Assets/
│   ├── styles.css         # Main stylesheet
│   └── images/            # Image assets
└── Reference/             # Design references (where applicable)
```

### CSS Organization:

1. **CSS Custom Properties** (Design tokens)
2. **Reset/Base styles** (Normalize, typography)
3. **Layout styles** (Grid, containers)
4. **Component styles** (Cards, buttons, forms)
5. **Utility classes** (Spacing, alignment)
6. **Media queries** (Responsive breakpoints)

## 🚀 Getting Started

### Prerequisites

- Modern web browser
- Text editor (VS Code recommended)
- Local web server (optional, for best results)

### Running the Projects

1. **Clone/Download the repository**
2. **Navigate to any project folder**
3. **Open `index.html` in your web browser**

**For best results, serve via local HTTP server:**

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (if http-server is installed)
npx http-server

# Using VS Code Live Server extension
Right-click on index.html > "Open with Live Server"
```

## 🎯 Learning Outcomes Demonstrated

### Technical Skills:

- **HTML5 semantic markup** and accessibility
- **CSS3 advanced features** (Grid, Flexbox, Custom Properties)
- **Responsive web design** principles and implementation
- **Cross-browser compatibility** considerations
- **Performance optimization** techniques

### Design Skills:

- **UI/UX design principles**
- **Color theory** and typography
- **Information architecture**
- **Visual hierarchy** and content organization
- **Mobile-first design** approach

### Professional Practices:

- **Code organization** and documentation
- **Version control** best practices
- **Semantic markup** for maintainability
- **Accessibility compliance**
- **Performance considerations**

## 📊 Performance Considerations

### Optimization Techniques:

- **Efficient CSS selectors** for fast rendering
- **Optimized images** with appropriate formats
- **Minimal HTTP requests** through CSS consolidation
- **Font loading optimization** with Google Fonts display swap
- **Critical CSS** prioritization for above-the-fold content

### Metrics Goals:

- First Contentful Paint < 2s
- Largest Contentful Paint < 2.5s
- Cumulative Layout Shift < 0.1
- First Input Delay < 100ms

## 🐛 Known Issues & Future Enhancements

### Current Limitations:

- **Static content only** (no JavaScript interactivity)
- **Mock data** for contact forms and maps
- **Limited animation** (CSS-only transitions)

### Future Enhancements:

- JavaScript interactivity for forms and navigation
- Content Management System integration
- Advanced animations and micro-interactions
- Progressive Web App features
- Performance monitoring and analytics

## 📝 Development Notes

### Code Quality Standards:

- **Consistent indentation** (2 spaces)
- **Semantic naming conventions** for classes and IDs
- **Comprehensive commenting** for complex CSS
- **Validation compliance** (W3C HTML/CSS validators)

### Testing Methodology:

- **Cross-browser testing** on major browsers
- **Device testing** on various screen sizes
- **Accessibility testing** with screen readers
- **Performance testing** with Lighthouse

## 📞 Contact Information

**Developer:** Raheem Burgess  
**Email:** raheemkhalidburgess@icloud.com  
**Phone:** (876) 459-8150  
**GitHub:** [@sheathx](https://github.com/sheathx)  
**YouTube:** [@mightbekhalid](https://www.youtube.com/mightbekhalid)

## 📄 License

This project is created for educational purposes as part of university coursework. All code is original work by Raheem Burgess, Student ID: 2205869.

**Reference materials and inspiration:**

- Webflow templates used as design reference only
- All code implementation is original
- Images sourced from reference templates for educational use

---

**Last Updated:** September 26, 2025  
**Academic Institution:** University of Technology, Jamaica  
**Course:** Web Programming - Graded Lab 01
