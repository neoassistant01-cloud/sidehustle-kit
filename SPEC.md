# Side Hustle Kit MVP - Specification

## 1. Project Overview

**Project Name:** Side Hustle Kit
**Type:** Single-page Web Application (Single HTML File)
**Core Functionality:** A toolkit for creators to build, package, and sell digital products (templates, design assets, printables, prompts) - with product building wizard, pricing calculator, and analytics.
**Target Users:** Solo creators, freelancers, side hustle builders selling digital products

---

## 2. UI/UX Specification

### Layout Structure

- **Fixed Left Sidebar** (240px): Navigation, branding, quick stats
- **Main Content Area**: Dynamic content based on active view
- **No traditional header** - sidebar serves as navigation hub

### Responsive Breakpoints
- Desktop: ≥1024px (sidebar visible)
- Tablet: 768-1023px (collapsible sidebar)
- Mobile: <768px (hamburger menu, full-width content)

### Visual Design

**Theme:** "Workshop / Craft Studio" - warm, tactile, hands-on vibe. NOT corporate tech.

**Color Palette:**
- Background: `#1a1714` (deep warm charcoal)
- Surface: `#252220` (card backgrounds)
- Surface Elevated: `#2f2b28` (hover states, modals)
- Primary: `#e8a849` (warm amber/gold - CTAs, highlights)
- Secondary: `#c4785a` (terracotta - accents)
- Accent: `#7eb89e` (sage green - success states, stats)
- Text Primary: `#f5f0e8` (warm off-white)
- Text Secondary: `#a89f94` (muted warm gray)
- Border: `#3d3835` (subtle warm borders)

**Typography:**
- Headings: "DM Serif Display" (Google Fonts) - 700 weight
- Body/UI: "Outfit" (Google Fonts) - 400, 500, 600 weights
- Monospace (prices/stats): "JetBrains Mono"

**Font Sizes:**
- H1: 32px
- H2: 24px
- H3: 18px
- Body: 15px
- Small: 13px

**Spacing System:**
- Base unit: 8px
- Content padding: 24px
- Card padding: 20px
- Element gaps: 12px, 16px, 24px

**Visual Effects:**
- Cards: 1px solid border, subtle inner glow on hover
- Buttons: Slight lift with box-shadow on hover, 150ms transitions
- Active nav items: Left border accent + background tint
- Page transitions: Fade in (200ms)

### Components

**Sidebar:**
- Logo/brand mark at top
- Navigation links with icons (SVG)
- Mini stats summary at bottom (products count, total revenue)
- Collapse button for mobile

**Navigation Items:**
- Dashboard (home icon)
- Template Gallery (grid icon)
- Product Builder (plus icon)
- Packages (box icon)
- Pricing (calculator icon)
- My Products (list icon)
- Settings (gear icon)

**Cards:**
- Template card: thumbnail, title, category badge, price, quick actions
- Product card: name, type, price, status badge, edit/delete

**Buttons:**
- Primary: Amber background, dark text
- Secondary: Transparent, amber border
- Ghost: No border, text only with hover background

**Form Inputs:**
- Dark background (#1a1714)
- Border: #3d3835, focus: #e8a849
- Padding: 12px 16px
- Border-radius: 8px

**Badges/Tags:**
- Category tags: Pill shape, category-specific colors
- Status badges: Small, colored dots + text

---

## 3. Functionality Specification

### Views/Pages

#### 3.1 Dashboard (Home)
- Welcome message with date
- Quick stats cards: Total Products | Total Revenue | Packages Created | Avg Price
- Recent activity feed (last 5 products/packages created)
- Quick action buttons: "New Product" "New Package"

#### 3.2 Template Gallery
- Category filter tabs: All | Business Templates | Design Assets | Printables | Prompts
- Grid of template cards (3 columns desktop, 2 tablet, 1 mobile)
- Each card: preview image placeholder, title, category, base price, "Use Template" button
- Search input for filtering
- Click card to open template detail/preview modal

#### 3.3 Product Builder Wizard
- Multi-step form (4 steps):
  1. **Product Info**: Name, description, category
  2. **Details**: What's included (checklist), file format, delivery method
  3. **Pricing**: Base price, optionally "name your price" toggle
  4. **Preview & Save**: Summary card, save button
- Progress indicator at top
- Back/Next navigation
- Validation before advancing

#### 3.4 Package Builder
- Select existing products to bundle
- Package name & description
- Package pricing (discount from sum of individual)
- Create ZIP package (simulated - stores in localStorage)
- Shows savings percentage

#### 3.5 Pricing Calculator
- Input: Base price
- Calculator options:
  - Platform fee percentage (default 10%)
  - Payment processor fee (default 2.9% + $0.30)
  - Desired profit margin %
- Output: Your take-home, fees breakdown, recommended price

#### 3.6 My Products (Listing Management)
- Table/list view of all created products
- Columns: Name, Category, Price, Status, Date Created, Actions
- Status toggle: Draft / Published
- Edit/Delete actions
- Bulk actions: Select all, delete selected
- Sort by: Name, Price, Date

#### 3.7 Stats Dashboard
- Revenue over time chart (bar chart - CSS based, last 30 days mock data)
- Top selling products (list with revenue)
- Category breakdown (pie/donut visualization)
- All data from localStorage

#### 3.8 Settings
- Theme toggle (dark/light - bonus)
- Reset all data (with confirmation)
- Export data (JSON download)
- Import data (JSON upload)

### Data Handling

**localStorage Structure:**
```json
{
  "sidehustlekit_products": [...],
  "sidehustlekit_packages": [...],
  "sidehustlekit_stats": { "revenue": [], "sales": [] },
  "sidehustlekit_settings": { "theme": "dark" }
}
```

**Product Object:**
```json
{
  "id": "uuid",
  "name": "string",
  "description": "string",
  "category": "business|design|printable|prompt",
  "price": number,
  "includes": ["string"],
  "format": "string",
  "status": "draft|published",
  "createdAt": "ISO date",
  "updatedAt": "ISO date"
}
```

### Edge Cases
- Empty states for all lists (friendly illustrations/messages)
- Form validation with inline errors
- Confirmation before delete
- Handle localStorage quota exceeded (warn user)

---

## 4. Acceptance Criteria

1. ✅ Single HTML file loads without errors
2. ✅ Sidebar navigation works, switches views correctly
3. ✅ All 7 main views implemented and accessible
4. ✅ Product Builder Wizard completes all 4 steps and saves product
5. ✅ Package Builder allows selecting products and creating package
6. ✅ Pricing Calculator computes correct values
7. ✅ Template Gallery displays categorized templates with filter
8. ✅ My Products shows all products with edit/delete functionality
9. ✅ Stats Dashboard shows visualizations with localStorage data
10. ✅ Settings: export/import/reset work correctly
11. ✅ All data persists in localStorage across page reloads
12. ✅ Responsive design works on mobile/tablet
13. ✅ Visual design matches warm "workshop" aesthetic
14. ✅ No console errors on normal operation
