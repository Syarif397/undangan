# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a static wedding invitation website for Syaripudin & Istiqomah's wedding. The site is built with vanilla HTML, CSS, JavaScript, and Bootstrap 5, featuring a single-page application design with sections for countdown, ceremony details, RSVP form, and gift information.

## Common Development Commands

### Local Development
```bash
# Open the website in default browser (macOS)
open index.html

# Start a simple HTTP server for development
python3 -m http.server 8000
# Or using PHP
php -S localhost:8000

# Open in Chrome via VS Code launch configuration
code . && # Open VS Code, then F5 to launch
```

### File Serving
```bash
# Serve files for testing (recommended for audio/media functionality)
python3 -m http.server 8000 && open http://localhost:8000
```

## Architecture & Code Structure

### Core Components

**Main Entry Point**: `index.html` - Single-page wedding invitation containing all sections

**Styling**: `style.css` - Custom styles with CSS variables for theming, responsive design with Bootstrap 5 integration

**Key Sections**:
- Hero section with countdown timer and entrance animation
- Navigation with offcanvas mobile menu
- Couple introduction with photos
- Quranic verse and Hadith sections with Arabic text
- Event information with Google Maps integration
- RSVP form with Google Apps Script backend
- Gift information with bank account details
- Audio player with background music

### External Dependencies

**CDN Resources**:
- Bootstrap 5.3.8 (CSS & JS)
- Bootstrap Icons 1.13.1
- Google Fonts (Sacramento, Work Sans)

**Local Dependencies**:
- `Countdown/simplyCountdown.umd.js` - Countdown timer library
- `Countdown/default.min.css` - Countdown styling
- `audio/` - Wedding background music files
- `img/` - Couple photos and background images

### JavaScript Architecture

**Core Features**:
- Scroll control system (disable on load, enable on invitation open)
- Audio player with play/pause controls and volume management
- Countdown timer initialization with Indonesian localization
- RSVP form submission via Fetch API to Google Apps Script
- URL parameter parsing for personalized guest names
- Disqus comments integration

**State Management**:
- Audio playing state (`isPlayingAudio`)
- Scroll behavior control (`disableScroll`/`enableScroll`)
- Form submission handling with error management

### Styling System

**CSS Variables**:
```css
--pink: #f14e95;    /* Primary accent color */
--bg: #0a0a0a;      /* Dark background */
--shadow: 0 2px 2px rgb(0 0 0 / 0.5); /* Consistent shadows */
```

**Responsive Breakpoints**:
- Extra Large: max-width 1200px
- Laptop: max-width 922px
- Tablet: max-width 768px  
- Mobile: max-width 576px

**Background Images**:
- Hero: `img/bg-prewed.png`
- Home: `img/bg prwd1.png`
- Quran: `img/bg-alquran.jpg`
- Hadith: `img/bg-alhadits.jpg`

## Important Integration Points

### RSVP Form Backend
Form submits to Google Apps Script endpoint: `https://script.google.com/macros/s/AKfycbxKSx_8F0VDMJBM8ez2_REx7ulTLWsSriLyRNjkY_65AkFp6RnfHjTxVGIl79OT1C5ysw/exec`

### External Services
- Google Maps integration for venue location
- Disqus comments system (saqo-wedding.disqus.com)
- Font loading from Google Fonts API

### Media Files
- Audio files in `audio/` directory require proper MIME type serving
- Images should be optimized for web delivery
- Background images are referenced directly in CSS

## Development Notes

### Testing Considerations
- Audio functionality requires HTTPS or localhost serving (not file:// protocol)
- Form submission testing requires network connectivity
- Responsive design should be tested across all breakpoint ranges
- Arabic text rendering should be verified across browsers

### Performance Optimization
- Images in `img/` folder should be optimized for web
- Audio files should be compressed for faster loading
- Consider lazy loading for images below the fold

### Deployment
This is a static site that can be deployed to any web server or CDN. Ensure:
- All file paths are properly served
- Audio MIME types are correctly configured
- HTTPS is enabled for audio functionality
- Form submission endpoint remains accessible

## File Structure
```
├── index.html              # Main website file
├── style.css               # Custom styles and responsive design
├── .vscode/
│   └── launch.json         # VS Code debugging configuration
├── Countdown/
│   ├── simplyCountdown.umd.js  # Third-party countdown library
│   └── default.min.css     # Countdown styling
├── audio/                  # Background music files
├── img/                    # Photos and background images
└── WARP.md                 # This file
```