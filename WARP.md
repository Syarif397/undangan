# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a static wedding invitation website ("Saqo Wedding") for Syaripudin & Istiqomah's wedding. The site is built with vanilla HTML, CSS, and JavaScript using Bootstrap 5 for responsive design. It features a countdown timer, RSVP form, Islamic verses, and gift information sections.

## Architecture and Structure

### Main Components
- **index.html**: Single-page application containing all sections (hero, home, ayat, hadits, info, rsvp, gifts)
- **style.css**: Custom styles with CSS custom properties, responsive design, and section-specific styling
- **Countdown/**: Contains simplyCountdown.js library for the wedding countdown timer
- **img/**: Wedding photos and background images
- **audio/**: Wedding nasheed audio files that autoplay after user interaction

### Key Features
- **Responsive design**: Mobile-first approach with media queries for different screen sizes
- **Countdown timer**: Dynamic countdown to wedding date (October 9, 2025)
- **RSVP integration**: Form submits to Google Apps Script for data collection
- **Audio player**: Auto-playing wedding nasheed with custom controls
- **Scroll management**: Disables scroll initially, enables after "Lihat Undangan" button click
- **URL parameters**: Supports personalized invitations via `?n=name&p=pronoun` parameters
- **Comments system**: Disqus integration for guest messages

### Section Structure
1. **Hero**: Landing screen with countdown and call-to-action
2. **Home**: Couple introduction with photos
3. **Ayat**: Quranic verse about marriage (Ar-Rum: 21)
4. **Hadits**: Islamic hadith about marriage
5. **Info**: Event details, location, and timing
6. **RSVP**: Guest confirmation form
7. **Gifts**: Banking details for wedding gifts

## Development Commands

### Local Development
```bash
# Start local server using Python (recommended)
python3 -m http.server 8000
# Access at: http://localhost:8000

# Alternative using PHP
php -S localhost:8000
```

### File Management
```bash
# View project structure
find . -type f -name "*.html" -o -name "*.css" -o -name "*.js" | grep -v node_modules

# Check file sizes (important for web performance)
du -sh img/* audio/*

# Optimize images (if needed)
# Note: Consider compressing images in img/ directory for better performance
```

### Git Operations
```bash
# Check current status
git status

# Add and commit changes
git add .
git commit -m "Update wedding details"

# Check git history for changes
git log --oneline -10
```

## Code Patterns and Architecture

### CSS Architecture
- Uses CSS custom properties (`:root`) for consistent theming
- Pink color scheme (`--pink: #f14e95`) as primary brand color
- Dark background (`--bg: #0a0a0a`) for contrast sections
- Responsive breakpoints: 1200px (xl), 992px (laptop), 768px (tablet), 576px (mobile)

### JavaScript Patterns
- **Countdown initialization**: Uses simplyCountdown library with Indonesian language labels
- **Scroll management**: Custom functions `disableScroll()` and `enableScroll()`
- **Audio control**: Toggle play/pause with visual feedback
- **Form handling**: AJAX form submission with fetch API
- **URL parameter handling**: Dynamic content based on guest name/pronoun

### Form Integration
The RSVP form connects to Google Apps Script:
```javascript
// Form endpoint
action="https://script.google.com/macros/s/AKfycbxKSx_8F0VDMJBM8ez2_REx7ulTLWsSriLyRNjkY_65AkFp6RnfHjTxVGIl79OT1C5ysw/exec"
```

## Key Configuration Points

### Countdown Timer Settings
```javascript
// Located in index.html around line 277
year: 2025, month: 10, day: 9, hours: 9
```

### Audio Settings
```javascript
// Volume and autoplay settings around line 331
song.volume = 0.1;
```

### Responsive Image Handling
- Couple photos: `img/Syarif.jpeg`, `img/Isti.jpeg`
- Background images: Referenced in CSS with `url()` functions
- Optimize images for web delivery

## Content Management

### Personalization
- Guest names via URL parameters: `?n=GuestName&p=Bapak/Ibu`
- Automatically populates RSVP form with guest name
- Supports Indonesian honorifics (Bapak/Ibu/Saudara/i)

### Text Content
- All content is in Indonesian (Bahasa Indonesia)
- Islamic marriage verses and hadith included
- Wedding date: Thursday, October 9, 2025
- Venue: Kel. Tua Tunu Indah, Kec. Gerunggang, Kota Pangkalpinang

## Performance Considerations

### External Dependencies
- Bootstrap 5.3.8 (CSS and JS)
- Google Fonts (Sacramento and Work Sans)
- Bootstrap Icons
- Disqus comments system

### Asset Optimization
- Images should be compressed for web delivery
- Audio files may need compression for faster loading
- Consider lazy loading for images below the fold

## Browser Compatibility
- Uses modern JavaScript features (fetch, arrow functions)
- CSS Grid and Flexbox for layouts
- Should work in all modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile-optimized with viewport meta tag

## Wedding Event Details
- **Groom**: Syaripudin (son of Bpk. Sapi'i and Ibu Mariyatul Kibtiyah)
- **Bride**: Istiqomah (daughter of Bpk. Jum'at (Alm) and Ibu Hopsah)
- **Date**: Thursday, October 9, 2025
- **Time**: 09:00-11:00
- **Venue**: JL. Kamp Melayu, RT/RW: 005/002, Kel. Tua Tunu Indah, Kec. Gerunggang, Kota Pangkalpinang