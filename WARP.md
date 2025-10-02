# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a single-page wedding website for Syaripudin & Istiqomah's wedding ceremony. The site is a static HTML/CSS/JavaScript application featuring:

- Wedding countdown timer
- RSVP form integration with Google Apps Script
- Photo gallery and couple information
- Islamic wedding verses (Quran & Hadith)
- Gift/donation information
- Audio controls for background music
- Mobile-responsive design using Bootstrap 5

## Development Commands

### Local Development
```bash
# Open the website in default browser
open index.html

# Start a local HTTP server (if needed for testing)
python3 -m http.server 8000
# or
npx serve .
```

### Debugging
```bash
# The project includes VS Code launch configuration
# Use F5 in VS Code to launch with Chrome debugger
```

## Architecture & Structure

### Core Files
- `index.html` - Main wedding page with all sections
- `style.css` - Custom styling with CSS variables and responsive design
- `Countdown/simplyCountdown.umd.js` - Third-party countdown library
- `Countdown/default.min.css` - Countdown component styling

### Asset Organization
- `img/` - Background images, couple photos
- `audio/` - Wedding background music (nasheed)
- `.vscode/` - VS Code debugging configuration

### Key Components

#### Countdown Timer
- Uses simplyCountdown.umd.js library
- Configured for wedding date: October 9, 2025, 09:00
- Supports Indonesian language labels
- Responsive circular design

#### RSVP System
- Form submits to Google Apps Script endpoint
- Fields: name, guest count, attendance status
- Integrated with Disqus for comments

#### Navigation & UX
- Sticky navigation with offcanvas mobile menu
- Scroll behavior control (disabled initially, enabled after hero interaction)
- Audio controls with play/pause functionality
- Bootstrap 5 framework for responsive grid

#### Styling System
- CSS custom properties for theming (--pink, --bg, --shadow)
- Mobile-first responsive design with multiple breakpoints
- Font mixing: Sacramento (cursive) for headings, Work Sans for body
- Background image sections for different content areas

### External Dependencies
- Bootstrap 5.3.8 (CSS & JS)
- Bootstrap Icons
- Google Fonts (Sacramento, Work Sans)
- simplyCountdown library
- Disqus commenting system

### Content Sections
1. Hero with countdown
2. Couple introduction
3. Quranic verse (Ar-Rum: 21)
4. Wedding hadith
5. Event information with Google Maps link
6. RSVP form
7. Gift/donation banking details

### URL Parameters
- `n` - Guest name parameter
- `p` - Pronoun parameter for personalized greeting

## Technical Notes

### Performance Considerations
- All external dependencies loaded via CDN
- Minified countdown library
- Optimized images should be used for web

### Browser Compatibility
- Modern browsers supporting ES6+ features
- CSS Grid and Flexbox layout
- HTML5 audio element for background music

### Responsive Design
- Mobile-first approach
- Breakpoints: 576px, 768px, 992px, 1200px
- Progressive font sizing adjustments
- Collapsible navigation for mobile devices