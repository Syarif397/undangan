# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is "Saqo Wedding" - a static wedding invitation website for Syaripudin & Istiqomah's wedding on October 9, 2025. The site is built with vanilla HTML, CSS, and JavaScript using Bootstrap 5 for styling and responsiveness.

## Architecture

### Core Structure
- **Frontend**: Single-page application using vanilla HTML/CSS/JS
- **Styling Framework**: Bootstrap 5.3.8 with custom CSS variables and media queries
- **External Dependencies**: 
  - Bootstrap Icons for iconography
  - Google Fonts (Amiri, Sacramento, Work Sans) for typography
  - simplyCountdown library for countdown functionality
  - Disqus for comment system

### Key Components

**Main Sections**:
- Hero section with countdown timer and invitation opener
- Navigation with sticky navbar and off-canvas mobile menu
- Home section with couple introduction and photos
- Religious sections (Quranic verse and Hadith)
- Event information with Google Maps integration
- RSVP form with Google Apps Script backend
- Gift/donation information with bank details
- Audio player with wedding nasheed

**Custom JavaScript Features**:
- Scroll control (disabled until invitation is opened)
- Background audio management with play/pause controls  
- RSVP form submission to Google Sheets via Google Apps Script
- URL parameter parsing for personalized invitations (name and pronoun)
- Bootstrap integration for responsive navbar and modals

### File Organization
```
├── index.html              # Main HTML file
├── style.css              # Custom styles and responsive design
├── Countdown/             # Countdown library assets
│   ├── default.min.css    # Countdown styling
│   └── simplyCountdown.umd.js
├── img/                   # Wedding photos and background images
├── audio/                 # Wedding nasheed audio files
└── .vscode/               # VS Code launch configuration
```

## Development Commands

### Local Development
```bash
# Open in default browser (macOS)
open "index.html"

# Or start a simple HTTP server (recommended for full functionality)
python3 -m http.server 8000
# Then visit http://localhost:8000

# Alternative with Node.js
npx serve .
```

### Testing RSVP Integration
The RSVP form submits to a Google Apps Script endpoint. When testing:
- Form submissions will trigger real backend calls
- Check browser console for submission status
- Test with various input combinations (1-5 guests, attend/not attend)

### Audio Testing
- Audio autoplay may be blocked by browser policies
- Test audio controls functionality across different browsers
- Verify audio file paths are correct and files are accessible

## Key Development Considerations

### Responsive Design
- Mobile-first approach with Bootstrap grid system
- Custom breakpoints at 922px (laptop), 768px (tablet), 576px (mobile)
- Font scaling using `html { font-size: %}` for different screen sizes
- Countdown timer padding adjusts per breakpoint

### Personalization Features
- URL parameters `n` (name) and `p` (pronoun) for personalized invitations
- Default fallback: "Bapak/Ibu/Saudara/i" if no parameters provided
- Name automatically populates RSVP form field

### Performance Optimizations  
- Local hosting of countdown library (not CDN)
- Compressed/optimized background images
- CSS custom properties for consistent theming
- Minimal external dependencies

### Browser Compatibility
- Bootstrap 5 requires modern browsers (IE11+ support dropped)
- Audio autoplay requires user interaction on most browsers
- CSS Grid and Flexbox used extensively

## External Integrations

### Google Apps Script (RSVP)
- Endpoint: `https://script.google.com/macros/s/AKfycbxKSx_8F0VDMJBM8ez2_REx7ulTLWsSriLyRNjkY_65AkFp6RnfHjTxVGIl79OT1C5ysw/exec`
- Handles form submissions and likely stores in Google Sheets
- Returns success/error responses for user feedback

### Disqus Comments
- Site identifier: `saqo-wedding.disqus.com`
- Embedded in RSVP section for guest messages

### Google Maps
- Direct link integration for venue location
- Target: `https://maps.app.goo.gl/PCC7Yvmx8jqJHTn36`

## VS Code Configuration
The project includes a launch configuration for opening index.html directly in Chrome for debugging.