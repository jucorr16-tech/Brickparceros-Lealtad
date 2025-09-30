# Design Guidelines: Lego Community Loyalty Program

## Design Approach
**Reference-Based Approach** drawing inspiration from:
- **Lego Brand Aesthetics**: Bold primary colors, playful geometry, organized layouts
- **Duolingo**: For rank progression and achievement visualization
- **Starbucks Rewards**: For points tracking and tier displays
- **Nintendo Switch Online**: For clean gamification UI

**Core Principle**: Create a vibrant, playful experience that feels like building with Lego - modular, colorful, and rewarding.

## Color Palette

**Light Mode:**
- Primary Blue: 214 100% 45% (Lego classic blue)
- Primary Red: 0 85% 55% (Lego brick red)
- Primary Yellow: 48 100% 50% (Lego bright yellow)
- Success Green: 142 76% 45%
- Background: 0 0% 98%
- Surface: 0 0% 100%
- Text Primary: 222 47% 11%
- Text Secondary: 215 16% 47%
- Border: 214 32% 91%

**Dark Mode:**
- Primary Blue: 214 100% 60%
- Primary Red: 0 85% 65%
- Primary Yellow: 48 100% 60%
- Success Green: 142 76% 55%
- Background: 222 47% 8%
- Surface: 222 47% 11%
- Text Primary: 0 0% 98%
- Text Secondary: 217 10% 70%
- Border: 217 10% 25%

## Typography
- **Primary Font**: 'Inter' (Google Fonts) - clean, modern, highly legible
- **Display Font**: 'Poppins' (Google Fonts) - friendly, rounded for headings and rank names
- **Headings**: Poppins, bold (700), sizes from text-4xl to text-xl
- **Body**: Inter, regular (400) and medium (500), text-base
- **Small Text**: Inter, medium (500), text-sm

## Layout System
**Spacing Units**: Tailwind spacing of 2, 4, 6, 8, 12, 16, 20, 24
- Component padding: p-6 (mobile), p-8 (desktop)
- Section spacing: space-y-8 (mobile), space-y-12 (desktop)
- Grid gaps: gap-4 (cards), gap-6 (larger layouts)
- Container: max-w-7xl with px-6

## Component Library

### Navigation
- **Header**: Sticky top navigation with logo left, user profile/points right
- **Mobile**: Hamburger menu with slide-out drawer
- **User Badge**: Small circular avatar with current points displayed inline

### Dashboard Cards
- **Rank Progress Card**: Large featured card with:
  - Current rank badge (illustrated naval insignia)
  - Progress bar to next rank (gradient fill)
  - Points remaining display
  - Animated confetti on rank-up
  
- **Points Summary Card**: Grid showing total points, points this week, and streak counter

- **Quick Scan Card**: Prominent QR scanner access with camera icon and bright CTA

### Rank Display System
- **Rank Badges**: Circular badges (80x80px) with naval insignia icons from Heroicons
- **Rank Names**: Display in Poppins font with metallic text effects using gradients
- **Progress Visualization**: Horizontal progress bar with milestone markers for all 20 ranks
- **Rank Grid**: 4-column grid (mobile: 2-column) showing all ranks with lock icons for unachieved

### Points History
- **Timeline View**: Vertical timeline with:
  - Action icon (shopping bag, calendar, star)
  - Points earned in bold
  - Action description and timestamp
  - Color-coded by action type (blue: purchase, red: event, yellow: community)

### QR Code Interface
- **Scanner Modal**: Full-screen camera view with centered scanning frame
- **Generation Interface**: Form with action dropdown, points input, and instant preview
- **Code Display**: QR code with descriptive label and point value badge

### Forms & Inputs
- **Input Fields**: Rounded (rounded-lg), bordered, with focus states using primary blue
- **Buttons**: 
  - Primary: bg-blue with white text, rounded-lg, py-3 px-6
  - Secondary: border-2 with blue border, blue text
  - Success: bg-green for point additions
- **Select Dropdowns**: Custom styled with Heroicons chevron

### Animations
- **Rank Up**: Confetti burst + badge scale animation
- **Points Added**: Number count-up animation + success checkmark
- **Progress Bar**: Smooth width transition on updates
- **Micro-interactions**: Subtle scale on card hover (scale-105)

## Page-Specific Layouts

### Login/Signup Page
- Split layout: Left side with Lego-themed illustration, right side with form
- Centered card on mobile
- Logo prominently displayed
- Social proof: "Join 5,000+ Lego fans" tagline

### Dashboard (Main Screen)
- **Hero Section**: Welcome message + current rank badge + total points (py-12)
- **Three-Column Grid** (desktop) / Single column (mobile):
  - Column 1: Rank progress card + Quick scan CTA
  - Column 2: Points summary + Recent activity (3 items)
  - Column 3: Leaderboard preview + Next rank goal
- Spacing: py-16 sections

### Profile Page
- **Header**: Large rank badge + username + join date
- **Stats Grid**: 2x2 grid (total points, current rank, events attended, purchases made)
- **Full Points History**: Paginated timeline view
- **Achievements Section**: Grid of earned badges (coming soon placeholder)

### Admin: QR Code Generator
- Simple form layout with instant preview
- Grid of recently generated codes
- Download button for each QR code

## Images

### Hero/Illustration Needs
- **Login Page**: Colorful Lego brick illustration (abstract geometric pattern using primary colors)
- **Empty States**: Friendly illustrations for:
  - No points history yet
  - No scans yet
  - Rank locked states
- **Rank Insignias**: Use Heroicons (shield, star, badge-check, etc.) styled with gradients to represent naval ranks
- **Profile Avatars**: User-uploaded or default Lego minifigure style placeholders

### Image Placement
- No large hero image on dashboard (data-focused)
- Small decorative elements throughout (Lego brick accents)
- Rank badges as primary visual elements

## Accessibility
- Maintain dark mode consistency across all inputs and text fields
- Color contrast ratio minimum 4.5:1 for text
- Focus indicators on all interactive elements
- Alt text for all rank badges and icons
- Keyboard navigation support for QR scanner modal

## Visual Personality
- **Playful but Professional**: Balance fun Lego aesthetics with functional app design
- **Achievement-Focused**: Visual celebration of progress and milestones
- **Community-Oriented**: Warm, welcoming, encouraging participation
- **Modular Design**: Components snap together like Lego bricks - clean edges, organized grid