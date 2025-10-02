# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a wedding invitation website for Syaripudin & Istiqomah's wedding. It's a static HTML website with interactive features including a countdown timer, RSVP form, and background music. The site is designed in Indonesian language with Islamic wedding elements.

## Technology Stack

- **Frontend**: Pure HTML5, CSS3, and vanilla JavaScript
- **Styling**: Bootstrap 5.3.8 with custom CSS
- **Fonts**: Google Fonts (Amiri, Sacramento, Work Sans)
- **Icons**: Bootstrap Icons
- **Third-party Libraries**:
  - simplyCountdown for countdown timer
  - Disqus for comments
- **Form Handling**: Google Apps Script for RSVP submissions

## Development Commands

Since this is a static website, there are no build commands or package managers involved. Development workflow is straightforward:

### Running Locally
```bash
# Open the website in default browser (macOS)
open index.html

# Or serve with Python's built-in server for better development experience
python3 -m http.server 8000
# Then visit http://localhost:8000
```

### VSCode Launch Configuration
The project includes a `.vscode/launch.json` file configured to launch `index.html` directly in Chrome for debugging.

## Project Structure

```
├── index.html          # Main HTML file containing all sections
├── style.css           # Custom styling and responsive design
├── Countdown/          # Countdown timer library files
│   ├── default.min.css
│   └── simplyCountdown.umd.js
├── img/                # Images and background assets
│   ├── Syarif.jpeg     # Groom photo
│   ├── Isti.jpeg       # Bride photo
│   ├── bg-prewed.png   # Hero section background
│   ├── bg prwd1.png    # Home section background
│   ├── bg-alquran.jpg  # Quranic verse section background
│   └── bg-alhadits.jpg # Hadith section background
├── audio/              # Wedding music files
│   ├── Wedding Nasheed.mp3  # Main background music
│   └── Maher Zain - Baraka Allahu Lakuma.mp3
└── .vscode/           # VSCode configuration
    └── launch.json    # Debug configuration for Chrome
```

## Code Architecture

### Single Page Application Structure
The website is built as a single-page application using HTML sections:

1. **Hero Section** (`#hero`): Landing page with countdown timer and invitation opener
2. **Navigation** (`.mynavbar`): Sticky Bootstrap navbar with offcanvas mobile menu
3. **Home Section** (`#home`): Introduction and couple photos
4. **Ayat Section** (`#ayat`): Quranic verse about marriage (QS. Ar-Rum: 21)
5. **Hadits Section** (`#hadits`): Islamic hadith about marriage
6. **Info Section** (`#info`): Wedding ceremony details and location
7. **RSVP Section** (`#rsvp`): Guest confirmation form with Disqus comments
8. **Gifts Section** (`#gifts`): Bank account details for wedding gifts
9. **Footer**: Copyright and credits

### Key JavaScript Functionality

#### Scroll Management
- `disableScroll()`: Prevents scrolling on initial load (hero section)
- `enableScroll()`: Enables smooth scrolling and starts background music

#### Audio Controls
- Auto-playing background music with volume controls
- Interactive audio icon for play/pause functionality
- Music starts when user clicks "Lihat Undangan" button

#### Dynamic Content
- URL parameters for personalized invitations (`?n=name&p=pronoun`)
- Automatic name pre-filling in RSVP form

#### Form Handling
- RSVP form submits to Google Apps Script endpoint
- Client-side validation and success/error feedback

### CSS Architecture

#### CSS Variables
```css
:root {
    --pink: #f14e95;    /* Primary brand color */
    --bg: #0a0a0a;      /* Dark background */
    --shadow: 0 2px 2px rgb(0 0 0 / 0.5);  /* Consistent shadow */
}
```

#### Responsive Design
- Bootstrap grid system with custom media queries
- Mobile-first approach with offcanvas navigation
- Background images with proper positioning for various screen sizes

#### Typography Hierarchy
- **Sacramento**: Script font for headings and decorative text
- **Amiri**: Arabic-style serif for religious content
- **Work Sans**: Clean sans-serif for body text

## Development Notes

### Personalized Invitations
The site supports personalized invitations via URL parameters:
- `?n=GuestName` - Guest's name
- `?p=Pronoun` - Appropriate pronoun (default: "Bapak/Ibu/Saudara/i")

### Form Integration
RSVP submissions are handled by Google Apps Script. The endpoint URL is:
`https://script.google.com/macros/s/AKfycbxKSx_8F0VDMJBM8ez2_REx7ulTLWsSriLyRNjkY_65AkFp6RnfHjTxVGIl79OT1C5ysw/exec`

### Audio Considerations
- Background music auto-plays but requires user interaction due to browser policies
- Audio files are in MP3 format for broad compatibility
- Volume is set to 10% to avoid being intrusive

### Countdown Timer Configuration
The countdown targets October 9, 2025, 9:00 AM (wedding ceremony time) with Indonesian language labels.

### Comments System
Uses Disqus with site shortname "saqo-wedding" for guest comments and wishes.