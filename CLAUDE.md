# CLAUDE.md - AI Assistant Guide for CSS Cartridges

**Last Updated:** November 15, 2025
**Project:** CSS Cartridges - Pure CSS/HTML Gaming Cartridge Templates

---

## Project Overview

This project creates realistic gaming cartridge templates using only CSS and HTML - no JavaScript, no canvas, no images (except for user-uploaded labels). It's an exercise in advanced CSS Grid layout and visual design techniques.

**Inspiration:** [Manz.dev](http://manz.dev) and [this Reddit post](https://www.reddit.com/r/webdev/comments/18fjmyf/nintendo_gameboy_cartridge_css/)

**Creator:** Bobby Reed ([GitHub](https://github.com/bobbyreed))

**Live Purpose:** Templates are designed to be reusable for the creator's [Professor Arcade](https://professor-arcade.life) project, where cartridges will be programmatically generated.

---

## Repository Structure

```
css-cartridges/
├── index.html           # Main HTML file with cartridge demos
├── style.css            # All CSS styling (cartridge-specific sections)
├── nes-label-blank.png  # Template/reference image for NES labels
├── README.md            # Brief project description
└── CLAUDE.md            # This file - AI assistant guide
```

### Key Files

- **index.html**: Contains the cartridge HTML structure using semantic custom elements (`<cartridge>`) and CSS Grid
- **style.css**: CSS-only visual rendering using Grid, gradients, borders, and SVG
- **nes-label-blank.png**: Reference image for label dimensions

---

## Codebase Architecture

### HTML Structure Pattern

Each cartridge type follows this pattern:
```html
<div id="cartridge-type">
    <h2 class="cart-type">Cartridge Name</h2>
    <div class="[type]-container">
        <cartridge class="[type]">
            <!-- Grid elements defined left-to-right, top-to-bottom -->
            <!-- Elements are positioned using grid-area -->
        </cartridge>
    </div>
</div>
```

### CSS Grid Philosophy

**Critical Understanding:** The project uses CSS Grid with explicit line-based positioning.

#### Grid Setup (NES Example)
```css
.nes {
    display: grid;
    aspect-ratio: 5/4;
    grid-template: 1fr 10fr 1fr 1fr 1fr 1fr / 0.25fr 0.3fr 0.25fr 1fr 3fr 0.25fr 0.3fr 0.25fr;
    /*             rows (6 total)        /  columns (8 total)                                */
}
```

#### Grid Positioning Pattern
- Elements use `grid-area: row-start / col-start / row-end / col-end`
- Lines are numbered (not fractions)
- Example: `grid-area: 1 / 4 / 2 / 5;` means row 1-2, column 4-5

**Developer Note (from journal):** Initially confused `grid-area` by using fr units instead of line numbers. The breakthrough came from mapping the physical cartridge on a graph whiteboard.

---

## Current Cartridges

### 1. NES (Nintendo Entertainment System)

**Status:** Complete ✓
**Completed:** October 20, 2025

**Visual Features:**
- Top/bottom grip areas with striped pattern (linear-gradient)
- Left/right notches (top corners)
- Central label area with SVG container for user uploads
- Arrow indicator pointing down
- Cartoon-style rendering with thick borders

**Technical Highlights:**
- 6-row × 8-column grid layout
- Striped patterns using `linear-gradient` and `repeating-linear-gradient`
- SVG integration for label placeholder: `viewBox="0 0 300 335"`
- Rounded corners on grip sections
- Border management to create depth illusion

**Grid Breakdown:**
- Row 1: Top notches + top grip
- Rows 2-4: Side panels + label area + arrow
- Rows 5-6: Bottom sections + bottom grip

**Color Palette:**
- Base grey: `rgb(128, 128, 128)`
- Dark grey: `rgb(83, 83, 83)`
- Background: `lightgrey`

---

## Development Workflow

### Design Process (Learned Pattern)

The developer discovered an effective workflow:

1. **Physical Mapping First**
   - Print/obtain real cartridge reference
   - Map on graph paper/whiteboard
   - Count fractions and mark grid lines
   - This became the "transformational" reference point

2. **HTML Structure**
   - Write elements left-to-right, top-to-bottom (matches reading order)
   - Use semantic naming: `.left-notch`, `.grip`, `.cover-image`, etc.
   - Comment row transitions in HTML

3. **CSS Grid Implementation**
   - Define grid template (rows / columns)
   - Position elements using line numbers (not fractions)
   - Use `grid-area` for explicit placement

4. **Visual Refinement**
   - Apply colors and gradients
   - Add borders for depth
   - Fine-tune with margins and padding
   - SVG for complex shapes (arrows, labels)

### Common Pitfalls (Documented)

1. **Grid Area Confusion**: Using fr units instead of line numbers in `grid-area`
   - WRONG: `grid-area: 1fr / 2fr / 3fr / 4fr`
   - RIGHT: `grid-area: 1 / 2 / 3 / 4`

2. **Responsive Sizing**: Use `aspect-ratio` to maintain cartridge proportions

3. **Stripe Alignment**: Getting striped patterns to align across different sections required careful calculation

---

## Git Workflow

### Branch Strategy
- Main development appears to happen on feature branches
- Branch naming: `claude/[session-id]` for AI-assisted work
- Standard descriptive branches for manual work

### Commit Message Pattern
```
[Action] [Brief description]
```

Examples from history:
- "Complete NES Cart journal."
- "Add stripes. Need to troubleshoot to get the extended grip the same."
- "Complete basic outline of NES cart. Still need to add the grip track thing."

**Convention:** Commits often include TODO notes in the message indicating next steps.

### Push Requirements
- Use `git push -u origin <branch-name>` for new branches
- Claude branches MUST start with `claude/` and end with session ID
- Retry logic: Up to 4 attempts with exponential backoff (2s, 4s, 8s, 16s) for network issues

---

## Coding Conventions

### CSS Organization

The `style.css` file uses section headers:
```css
/* --------------------------------------
 * [CARTRIDGE TYPE] CARTRIDGE
 * --------------------------------------
 */
```

### Naming Conventions

**Classes:** Descriptive, hyphen-separated
- `.left-notch`, `.right-side`, `.cover-image`
- `.grip-extend`, `.bottom-grip`

**Positioning:** Named by position + function
- `.left-bottom-side`, `.right-notch-left`

**Containers:** Type-prefixed
- `.nes-container`, `<cartridge class="nes">`

### CSS Patterns

**Gradients for Stripes:**
```css
/* Simple alternating */
background-image: linear-gradient(
    0deg,
    color1 25%,
    color2 25%,
    color2 50%,
    color1 50%, ...
);

/* Repeating pattern */
background-image: repeating-linear-gradient(
    0deg,
    color1 0px, color1 10px,
    color2 10px, color2 20px,
    ...
);
```

**Border Management:**
- Use `border: 2px solid black` for outlines
- Use `border-top: 2px solid grey` to hide internal borders
- Negative margins to overlay borders: `margin-top: -2px`

---

## Future Expansion Guidelines

### Adding New Cartridges

1. **Research Phase**
   - Find reference images
   - Map on graph paper
   - Identify unique features

2. **HTML Section**
   ```html
   <div id="new-type">
       <h2 class="cart-type">New Cartridge Type</h2>
       <div class="new-type-container">
           <cartridge class="new-type">
               <!-- Elements here -->
           </cartridge>
       </div>
   </div>
   ```

3. **CSS Section**
   - Add new section header in `style.css`
   - Define grid: `.new-type { display: grid; ... }`
   - Define container: `.new-type-container { ... }`
   - Position all child elements

4. **Documentation**
   - Update `index.html` dev journal
   - Update this CLAUDE.md file
   - Update README if significant

### Potential Cartridge Types

Based on retro gaming:
- Game Boy / Game Boy Color
- Game Boy Advance
- Sega Genesis
- Super Nintendo (SNES)
- Atari 2600
- N64 (challenging - more 3D appearance)

---

## Technical Constraints & Design Decisions

### No JavaScript
- Pure CSS/HTML only for visual rendering
- JavaScript will be added later in Professor Arcade for dynamic generation
- Keep templates JavaScript-free for portability

### SVG Integration
- Use SVG for complex shapes (arrows, curves)
- Use SVG containers for image placeholders
- Inline SVG in HTML, not external files

### Responsive Design
- Containers use `max-width` with percentage width
- Cartridges use `aspect-ratio` to maintain proportions
- Grid uses fr units for flexible scaling

### Browser Compatibility
- Modern browsers only (CSS Grid, aspect-ratio)
- No fallbacks needed (demo project)

---

## Working with This Codebase

### For AI Assistants

**When adding new cartridges:**
1. Always ask for reference images or descriptions first
2. Map out the grid structure before coding
3. Follow the existing naming conventions
4. Add section comments in CSS
5. Update the dev journal in `index.html`
6. Update this CLAUDE.md file

**When debugging:**
1. Check grid line numbers first (most common issue)
2. Verify border conflicts (overlapping borders)
3. Check margin offsets (used for border overlays)
4. Validate gradient directions and stop positions

**When refactoring:**
1. Keep cartridge sections independent
2. Don't add global styles that affect all cartridges
3. Maintain the visual accuracy - these are templates
4. Test responsive behavior at different widths

### Testing Checklist

- [ ] Cartridge maintains aspect ratio at different viewport sizes
- [ ] All borders appear correctly (no gaps or doubles)
- [ ] Gradients/patterns align properly across sections
- [ ] SVG elements scale correctly
- [ ] Container border shows cartridge correctly
- [ ] Visual matches reference image/cartridge

---

## Development Journal Pattern

The `index.html` file includes a dev journal section. When making significant changes, add entries:

```html
<li><em>MM/DD/YY</em> - Description of what was accomplished and any learnings.</li>
```

**Purpose:** Captures the development thought process and solutions to problems.

---

## Resources & References

- **CSS Grid Guide:** [CSS-Tricks Complete Guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
- **Gradients:** [MDN Linear Gradient](https://developer.mozilla.org/en-US/docs/Web/CSS/gradient/linear-gradient)
- **SVG in HTML:** [MDN SVG Tutorial](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial)

---

## Questions & Support

For issues or questions about this codebase:
1. Check the dev journal in `index.html` for historical context
2. Review this CLAUDE.md for patterns and conventions
3. Examine the existing NES cartridge as the reference implementation

---

## Quick Reference

**Grid Setup:**
```css
.cartridge-type {
    display: grid;
    aspect-ratio: width/height;
    grid-template: rows / columns;
}
```

**Element Positioning:**
```css
.element {
    grid-area: row-start / col-start / row-end / col-end;
}
```

**Container Pattern:**
```css
.type-container {
    max-width: 600px;
    width: 90%;
    border: 3px solid black;
    margin: 10px;
    padding: 10px;
}
```

**Stripe Pattern:**
```css
background-image: repeating-linear-gradient(
    0deg,
    dark-color 0px, dark-color 10px,
    light-color 10px, light-color 20px
);
```

---

*This document should be updated whenever significant changes are made to the codebase structure, conventions, or new cartridges are added.*
