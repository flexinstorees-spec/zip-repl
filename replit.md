# +350 Dinâmicas de Inglês

Sales landing page for "+350 Dinâmicas de Inglês" — a digital product targeting English teachers in Brazil, offering 350 ready-to-use classroom activities.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Pure HTML/CSS/JavaScript**: Single-page application built with vanilla web technologies
- **No Framework Dependencies**: Deliberately avoids React, Vue, Angular, or other frameworks
- **Three-File Structure**: index.html, style.css, script.js
- **Mobile-First Responsive Design**: CSS Grid and Flexbox

## Design System
- **CSS Custom Properties**: Root-level color variables (purple, green, etc.)
- **Color Palette**: Primary purple #8B5CF6, primary green #10B981, accent lavender #C084FC
- **Typography**: Inter font via Google Fonts
- **Icons**: Font Awesome 6.0

## Page Sections (top to bottom)
1. Urgency banner (dynamic date)
2. Hero — title + video embed (PandaVideo) + CTA
3. Pain section — 5 teacher pain points
4. Transformation section — 5 positive outcomes
5. O Que Você Vai Receber — 4 benefit cards
6. Como Funciona — 3-step process
7. Bônus — Flashcards, Músicas Interativas, Desenhos Educativos
8. Pricing — Básico R$10,00 / Premium R$19,90 (was R$97)
9. Testimonials — 3 English teacher testimonials
10. FAQ — 5 questions
11. Guarantee — 7-day money-back
12. Final CTA + delivery info
13. Footer

## Interactive Features
- Countdown timer on pricing section
- FAQ accordion
- Popup upgrade when user clicks Plano Básico
- Social proof notifications (bottom-left popups)
- Smooth scroll to plans

## External Dependencies
- Font Awesome 6.0 (cdnjs)
- Google Fonts (Inter)
- PandaVideo embed (hero video)
- Utmify pixel + UTM scripts

# Run & Operate

No build step. Open `index.html` directly or serve via any static server.
The "Server" workflow serves the files.

# Gotchas

- The video iframe src points to a PandaVideo embed — update the video ID when changing the sales video
- Bonus images (certificado-bonus.jpg, meditacao-bonus.jpg, pranayamas-bonus.jpg) are local files — replace with English-themed images when available
- Payment links on CTA buttons are currently `href="#"` — replace with actual checkout URLs before going live
