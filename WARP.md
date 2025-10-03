# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a static wedding website for Syaripudin & Istiqomah's wedding ceremony. The project is built with vanilla HTML, CSS, and JavaScript using Bootstrap 5 for responsive design and styling.

## Development Commands

### Local Development
```bash
# Open the website directly in browser
open index.html

# Or serve with Python (if you need a local server)
python3 -m http.server 8000
# Then visit http://localhost:8000

# Or with Node.js http-server (if installed)
npx http-server -p 8000
```

### VS Code Development
```bash
# The project includes VS Code launch configuration
# Use F5 or Run > Start Debugging to open index.html in Chrome
```

### Live Preview
```bash
# If using VS Code Live Server extension
# Right-click on index.html > "Open with Live Server"
```

## Project Structure

### Core Files
- `index.html` - Main wedding website with all sections
- `style.css` - Custom styles with CSS variables and responsive design
- `audio/` - Wedding background music files
- `img/` - Photos and background images for the couple and sections

### External Dependencies
- **Bootstrap 5.3.8** - CSS framework for responsive layout
- **Google Fonts** - Amiri (Arabic text), Sacramento (cursive headings), Work Sans (body text)
- **Bootstrap Icons** - Icon library
- **Simply Countdown** - Custom countdown widget in `Countdown/` directory
- **Disqus** - Comment system integration
- **Google Apps Script** - RSVP form backend integration

### Key Sections
- **Hero** - Landing section with countdown to wedding date (October 9, 2025)
- **Home** - Couple introduction with photos
- **Ayat/Hadits** - Religious verses in Arabic and Indonesian
- **Info** - Wedding ceremony details and Google Maps integration
- **RSVP** - Guest confirmation form
- **Gifts** - Bank account details for gifts

## Architecture Notes

### Responsive Design
- Uses Bootstrap grid system with custom breakpoints
- Custom media queries for laptop (992px), tablet (768px), and mobile (576px)
- CSS variables defined in `:root` for consistent theming (`--pink`, `--bg`, `--shadow`)

### JavaScript Features
- **Scroll Control**: Disables scrolling initially until user clicks "Lihat Undangan"
- **Audio Control**: Background wedding music with play/pause toggle
- **Countdown Timer**: Configured for October 9, 2025, 09:00 AM
- **RSVP Form**: Submits to Google Apps Script endpoint
- **URL Parameters**: Supports personalized invitations via `?n=name&p=pronoun` parameters

### Styling Approach
- CSS custom properties for maintainable theming
- Background images for different sections (pre-wedding, Quran, Hadith backgrounds)
- Glassmorphism effect on navigation bar
- Rotating animation for audio control icon

### Form Integration
- RSVP form connects to Google Sheets via Apps Script
- Disqus integration for guest comments
- Client-side form validation with Bootstrap classes

### Asset Management
- Images stored in `img/` directory (couple photos, backgrounds)
- Audio files in `audio/` directory
- External CDN dependencies for performance
- Local Simply Countdown library for customization

### Personalization Features
- URL parameter support for guest names
- Multilingual content (Arabic verses with Indonesian translations)
- Dynamic content loading based on URL parameters

## Development Notes

- The website is designed to be fully static and can be deployed to any web server
- No build process required - files can be opened directly in browser
- All external dependencies are loaded via CDN
- Custom countdown library allows for Indonesian language localization
- Background music auto-plays after user interaction (modern browser requirements)