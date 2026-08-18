# PDF Signature & Invisible Mark Finder

A tokenized, accessibility-first web tool for scanning PDF documents to detect digital signatures and invisible marks (watermarks/steganographic patterns). Built with semantic design tokens and WCAG 2.2 AA compliance.

[![WCAG 2.2 AA](https://img.shields.io/badge/WCAG-2.2%20AA-blue)](https://www.w3.org/WAI/WCAG2AA-Conformance)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Made with Montserrat](https://img.shields.io/badge/font-Montserrat-0080ff)](https://fonts.google.com/specimen/Montserrat)

##  Live Demo

[View live demo](https://your-demo-link.com) *(replace with your deployment URL)*

##  Overview

This tool provides a clean, documentation-site-style interface for PDF analysis. It simulates the detection of:
- **Digital signatures** - Cryptographic signature validation metadata
- **Invisible marks** - Watermarks, steganographic patterns, and hidden metadata

The interface follows ResearchGate's tokenized design system with strict accessibility standards.

##  Features
- **Drag & drop** or click-to-upload PDF support
- **Simulated scanning** with loading states
- **Clear visual results** with found/not-found badges
- **WCAG 2.2 AA compliant** - keyboard-first, focus-visible, contrast-checked
- **Responsive** - adapts to mobile and desktop viewports
- **Tokenized design** - no hardcoded values, uses semantic design tokens
- **Comprehensive state handling** - default, hover, focus-visible, active, disabled, loading, error

##  Design Tokens

| Category | Tokens |
|----------|--------|
| **Typography** | Montserrat, 12-40px scale |
| **Colors** | Primary (#0080ff), secondary (#111111), muted (#fffffe) |
| **Spacing** | 1px to 13.5px scale |
| **Radius** | 3px (xs), 60.5px (sm) |
| **Shadows** | Card shadow, focus ring |

##  Component Architecture

### Upload Zone
- Drag & drop with visual feedback
- File input with proper ARIA labels
- Handles invalid file types gracefully

### Buttons
- Primary scan button with loading state
- Secondary reset button
- All states: default, hover, focus-visible, active, disabled

### Results Display
- Individual result items with found/not-found status
- Detail sections with metadata
- Empty state with clear instructions

##  Responsive Behavior

- **Desktop**: Full-width layout with spacious spacing
- **Tablet**: Adjusted padding and font sizes
- **Mobile**: Stacked layout, smaller touch targets

##  Accessibility Features

- **Keyboard-first** - all interactions available via keyboard
- **Focus-visible** - clear focus indicators
- **ARIA labels** - descriptive roles and states
- **Color contrast** - all text meets WCAG 2.2 AA requirements (4.5:1 minimum)
- **Live regions** - screen reader announcements for results
- **Semantic HTML** - proper heading hierarchy and landmarks

##  Technical Implementation

### Technologies Used
- Vanilla HTML5
- CSS3 with custom properties (CSS variables)
- Vanilla JavaScript (ES6)
- Montserrat font from Google Fonts

### Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Android Chrome)

### Known Page Component Density
- Links: 31
- Cards: 2
- Buttons: 1
- Inputs: 1

##  Project Structure

```
pdf-signature-finder/
├── index.html          # Full implementation
├── README.md           # This file
└── LICENSE             # MIT license
```

##  Getting Started

### Prerequisites
- Any modern web browser
- Basic understanding of HTML/CSS/JS (for customization)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/pdf-signature-finder.git
```

2. Open `index.html` in your browser:
```bash
open index.html
# or
start index.html  # Windows
```

3. That's it! No build process or dependencies required.

### Customization

#### Change Design Tokens
Edit the CSS custom properties in the `:root` selector:

```css
:root {
  --color-text-primary: #0080ff;  /* Change primary color */
  --font-size-base: 12px;          /* Adjust base font size */
  --space-7: 10px;                 /* Modify spacing */
}
```

#### Modify Scan Logic
The `performScan()` function in the JavaScript section contains the mock analysis. Replace the `setTimeout` logic with actual PDF parsing:

```javascript
function performScan() {
  // Replace mock with actual PDF parsing
  // Use libraries like pdf-lib or pdf.js
}
```

##  Testing

### Accessibility Testing
- Use keyboard navigation (Tab, Enter, Space)
- Test with screen readers (NVDA, VoiceOver)
- Verify focus indicators are visible
- Check color contrast with tools like Lighthouse or WAVE

### Functional Testing
- Upload valid PDF files
- Test drag & drop
- Verify loading states
- Test edge cases (empty, invalid files)
- Reset functionality

##  Anti-Patterns Avoided

-  No low-contrast text
-  No hidden focus indicators
-  No one-off spacing exceptions
-  No ambiguous labels
-  No missing state definitions

##  Security Considerations

- File processing is client-side only
- No data uploaded to servers
- All processing occurs in the browser
- Input validation for file types

##  Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Contribution Guidelines
- Follow the existing tokenized design system
- Maintain WCAG 2.2 AA compliance
- Test all interactive states
- Update documentation

## License

Distributed under the MIT License. See `LICENSE` for more information.

## Acknowledgments

- Design system inspired by [ResearchGate](https://www.researchgate.net/)
- Accessibility guidelines from [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- Font family [Montserrat](https://fonts.google.com/specimen/Montserrat) by Julieta Ulanovsky

## Contact

Your Name - [@yourtwitter](https://twitter.com/yourtwitter) - email@example.com

Project Link: [https://github.com/yourusername/pdf-signature-finder](https://github.com/yourusername/pdf-signature-finder)

---

**Built with ❤️ and semantic tokens**
