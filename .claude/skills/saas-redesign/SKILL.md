---
name: saas-redesign
description: Redesign a Vue 3 application's UI from horizontal top-nav to a modern SaaS-style interface with collapsible vertical sidebar navigation, relocated filter bar, and professional dark theme.
---

# SaaS UI Redesign Skill

Transform a Vue 3 application from a traditional horizontal top-navigation layout into a modern SaaS-style interface with a collapsible vertical sidebar, top header bar, and relocated filter bar.

## Target Layout

### Before (Top Nav)
```
┌──────────────────────────────────────────────┐
│  Logo  │  Nav Tabs (links)   │ Lang │ Prof   │  ← Top Nav
├──────────────────────────────────────────────┤
│  Filters (sticky bar)                        │
├──────────────────────────────────────────────┤
│  Main Content (router-view)                  │
└──────────────────────────────────────────────┘
```

### After (SaaS Sidebar)
```
┌────────┬─────────────────────────────────────┐
│ Logo   │  Page Title         Lang │ Prof     │  ← Top header (56px)
│        ├─────────────────────────────────────┤
│ ☰ Nav  │  [Filter bar inside content area]   │
│ items  │                                     │
│ with   │  Main Content (router-view)         │
│ icons  │                                     │
│        │                                     │
│ ─────  │                                     │
│ Toggle │                                     │
└────────┴─────────────────────────────────────┘
```

## IMPORTANT: Delegation Rule

**ANY .vue file creation or modification MUST be delegated to the `vue-expert` subagent.** Do not directly edit .vue files — always use the vue-expert agent for template, script, and style changes.

## CSS Design Tokens

Define these CSS custom properties on `:root` or the app container:

```css
--sidebar-width: 240px;
--sidebar-collapsed-width: 64px;
--sidebar-bg: #0f172a;           /* Dark slate */
--sidebar-text: #94a3b8;         /* Muted text */
--sidebar-text-active: #ffffff;   /* Active item text */
--sidebar-accent: #2563eb;        /* Blue accent */
--sidebar-hover-bg: #1e293b;      /* Hover background */
--header-height: 56px;
--transition-speed: 0.2s;
```

## Sidebar Specification

### Structure
- Fixed position, full viewport height
- Width: 240px expanded, 64px collapsed
- Background: `--sidebar-bg` (#0f172a dark slate)
- Logo/brand at the top
- Navigation items with inline SVG icons + text labels
- Collapse toggle button at the bottom

### Navigation Items
Each nav item maps to an existing route. Use inline SVG icons (no external icon libraries):

| Label | Route | Icon |
|-------|-------|------|
| Overview | `/` | Grid/dashboard (4-square grid) |
| Inventory | `/inventory` | Box/package |
| Orders | `/orders` | Clipboard/list |
| Finance | `/spending` | Dollar sign/chart |
| Demand Forecast | `/demand` | Trending-up arrow |
| Reports | `/reports` | Bar chart |

### Active State
- Left border: 3px solid `--sidebar-accent`
- Background: `--sidebar-hover-bg`
- Text color: `--sidebar-text-active` (white)
- Use Vue Router's `router-link-active` / `router-link-exact-active` classes

### Hover State
- Background: `--sidebar-hover-bg`
- Text color: `--sidebar-text-active`

### Collapse Behavior
- Toggle via chevron button at sidebar bottom
- State stored in a `sidebarCollapsed` ref
- Persist collapse state in `localStorage`
- CSS class `.sidebar.collapsed` reduces width to `--sidebar-collapsed-width`
- Labels fade out: `opacity: 0` + `overflow: hidden` with CSS transition
- Icons remain centered in collapsed state
- CSS-only tooltips when collapsed: `::after` pseudo-element with `attr(data-label)`
- Auto-collapse on viewport width < 768px (resize listener)

```javascript
// Collapse state management in setup()
const sidebarCollapsed = ref(localStorage.getItem('sidebarCollapsed') === 'true')

const toggleSidebar = () => {
  sidebarCollapsed.value = !sidebarCollapsed.value
  localStorage.setItem('sidebarCollapsed', sidebarCollapsed.value)
}

// Auto-collapse on small screens
const handleResize = () => {
  if (window.innerWidth < 768) {
    sidebarCollapsed.value = true
  }
}
onMounted(() => window.addEventListener('resize', handleResize))
onUnmounted(() => window.removeEventListener('resize', handleResize))
```

## Top Header Bar Specification

- Replaces the old top navigation bar
- Height: `--header-height` (56px)
- White background with bottom border (`#e2e8f0`)
- Contains:
  - **Page title** (dynamic, derived from current route name)
  - **Language switcher** component (existing)
  - **Profile menu** component (existing)
- Positioned at the top of `.main-area` (right of sidebar)

## Filter Bar Relocation

- Move `FilterBar` component from the app shell into `<main class="main-content">`
- Render it above `<router-view>` inside the content area
- Remove sticky positioning (`position: sticky`, `top`, `z-index`)
- Remove `max-width` and centered margin from `.filters-container`
- The filter bar now scrolls naturally with content instead of being viewport-fixed

## File Modification Checklist

### Primary: `client/src/App.vue`
- **Template**: Restructure from `<nav>` top bar to `<aside class="sidebar">` + `<div class="main-area">` layout
- **Script**: Add `sidebarCollapsed` ref, `toggleSidebar()`, resize listener. Preserve all existing setup logic (auth, modals, tasks, filters, i18n)
- **Styles**: Add sidebar CSS (positioning, colors, transitions, tooltips), header CSS, main-area margin-left transition. Preserve all global component styles

### Secondary: `client/src/components/FilterBar.vue`
- Remove `position: sticky`, `top`, and `z-index` from `.filters-bar`
- Remove `max-width` and `margin: 0 auto` from `.filters-container`

### No Changes Needed
- Views (`client/src/views/*.vue`) — no modifications
- Router (`client/src/main.js`) — routes stay the same
- API client (`client/src/api.js`) — no changes
- Composables — no changes
- Backend — no changes

## CSS Implementation Notes

### Main Area Layout
```css
.main-area {
  margin-left: var(--sidebar-width);
  transition: margin-left var(--transition-speed) ease;
  min-height: 100vh;
}

/* When sidebar is collapsed */
.sidebar.collapsed ~ .main-area {
  margin-left: var(--sidebar-collapsed-width);
}
```

### Sidebar Transitions
```css
.sidebar {
  width: var(--sidebar-width);
  transition: width var(--transition-speed) ease;
}

.sidebar.collapsed {
  width: var(--sidebar-collapsed-width);
}

/* Label fade */
.nav-label {
  opacity: 1;
  transition: opacity var(--transition-speed) ease;
  white-space: nowrap;
  overflow: hidden;
}

.sidebar.collapsed .nav-label {
  opacity: 0;
  width: 0;
}
```

### Collapsed Tooltips (CSS-only)
```css
.sidebar.collapsed .nav-item {
  position: relative;
}

.sidebar.collapsed .nav-item:hover::after {
  content: attr(data-label);
  position: absolute;
  left: calc(var(--sidebar-collapsed-width) + 8px);
  top: 50%;
  transform: translateY(-50%);
  background: #1e293b;
  color: white;
  padding: 4px 12px;
  border-radius: 6px;
  font-size: 0.813rem;
  white-space: nowrap;
  z-index: 1000;
  pointer-events: none;
}
```

## Verification Steps

After applying the redesign:

1. All 6 routes render correctly with sidebar navigation
2. Active route is visually highlighted in the sidebar
3. Sidebar collapse/expand animates smoothly
4. Collapsed state persists across page reloads (localStorage)
5. CSS tooltips appear on hover when sidebar is collapsed
6. Sidebar auto-collapses below 768px viewport width
7. Filter bar displays inside content area and filters work correctly
8. Language switcher and profile menu work in the top header
9. All existing modals, overlays, and interactive features still function
10. No horizontal scrollbar or layout overflow issues
