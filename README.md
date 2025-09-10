# Ismail Yasser Ismail — Modern Portfolio

A single‑page portfolio with interactive 3D elements, built with TailwindCSS and Three.js.

## How to view

- Double‑click `index.html` to open it in your browser, or
- Serve locally for better caching/security (optional):

```powershell
# Windows PowerShell example
# Start a simple server on port 5500 (requires Node.js installed)
npx serve . -l 5500
# Then open http://localhost:5500
```

## Features

- **3D Background**: Animated floating geometric shapes with mouse parallax
- **Project Carousel**: Interactive project showcase using Swiper.js
- **Theme Switching**: Toggle between dark and light modes with theme-aware 3D elements
- **Sticky Hire Me Button**: Fixed position contact CTA
- **Mobile Responsive**: Fully responsive design for all devices
- **No Images Required**: Clean, text-based design (no local images needed)
- **Performance Optimized**: Animations pause when tab is not visible
- **Accessibility**: Respects prefers-reduced-motion settings

## External Dependencies

All dependencies are loaded via CDN:
- Three.js: For 3D animations
- TailwindCSS: For styling
- Swiper.js: For project carousel
- Inter font: For typography
