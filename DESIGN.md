# Design System Document: The Mid-Century Modernist

## 1. Overview & Creative North Star

### Creative North Star: "The Neon Nostalgic"
This design system moves beyond a mere "retro" theme to create a premium, editorial digital experience that captures the tactile soul of a 1950s roadside diner. It is high-contrast, bold, and whimsical, yet grounded in high-end design principles. We avoid the "generic template" look by utilizing a "Bento Box" layout logic—where content lives in highly rounded, distinct containers—and a "Sticker-Book" depth model that makes UI elements feel physical and collectible.

The experience breaks traditional rigid grids through intentional asymmetry: overlapping "stamped" badges (like the "70 Years" seal), "floating" product photography that breaks container boundaries, and a wavy footer transition that disrupts the horizontal monotony of standard web design.

---

## 2. Colors

### The Palette
We utilize a triad of **Cherry Red (#AB0029)**, **Soft Cream (#FBFBE2)**, and **Vintage Teal (#006B5F)**. This is supported by a Material Design-inspired functional tier.

*   **Primary (`primary`):** Cherry Red (#AB0029) for high-action items and brand emphasis.
*   **Secondary (`secondary`):** Vintage Teal (#006B5F) for navigational elements and category distinctions.
*   **Surface (`surface`):** Soft Cream (#FBFBE2). This is our primary canvas color, chosen to feel like aged parlor paper rather than a digital white.

### The "No-Line" Rule
**Explicit Instruction:** Do not use 1px solid borders to define sections.
Boundaries must be defined through background color shifts or the "Sticker" effect. Use `surface_container_low` (#F5F5DC) against a `surface` (#FBFBE2) background to create soft, organic separation.

### Surface Hierarchy & Nesting
Treat the UI as physical layers:
1.  **Base Layer:** `surface` (The "Counter").
2.  **Container Layer:** `surface_container` (The "Menu"). Use for large Bento Box cards.
3.  **Active Layer:** `surface_bright` or `secondary_container` (The "Plate"). Used for nested items like food categories or callouts.

### Signature Textures
Use a subtle transition from `primary` (#AB0029) to `primary_container` (#D21F3C) in buttons and hero accents to provide a "neon glow" or "enamel finish" that flat HEX codes cannot replicate.

---

## 3. Typography

The typography strategy relies on a "Script-to-Technical" contrast.

*   **Display & Headline (Epilogue / Pacifico Alternate):** Used for "The Hook." High-character script or bold editorial fonts convey the whimsical nature of 'Dair-ee Delite'.
*   **Title (Plus Jakarta Sans):** A clean, modern geometric sans used for section headers to ensure readability is never sacrificed for style.
*   **Body (Plus Jakarta Sans):** Generous line height (1.6) is required. This is the "Modernist" anchor in the vintage aesthetic.
*   **Technical Details (JetBrains Mono):** This is our "Diner Receipt" font. Use it for hours of operation, prices, and address details. It adds a layer of intentional, curated "utility" to the whimsey.

---

## 4. Elevation & Depth

### The Sticker Look
Instead of traditional material depth, use the **Sticker Effect**.
*   **Shadows:** Shadows must be extra-diffused. Use a 15% opacity of `on_surface` with a blur value of 20px-30px.
*   **The Lift:** When an element is hovered, increase its scale (1.02x) rather than just deepening the shadow. This mimics a sticker being peeled slightly off the page.

### Tonal Layering
Depth is achieved by stacking:
*   Place a `surface_container_highest` card on a `surface_container_low` background. This creates a natural "nested" feel without the need for harsh lines.

### Glassmorphism
For floating navigation bars or "New!" alerts, use a semi-transparent `surface` with a 10px `backdrop-blur`. This ensures the vibrant Teal and Red colors of the background assets bleed through, making the UI feel integrated into the environment.

---

## 5. Components

### Buttons
*   **Primary:** Cherry Red (`primary`) with highly rounded corners (`full`). Must include a subtle internal "glow" (top-down gradient) to mimic a plastic jukebox button.
*   **Secondary:** Vintage Teal (`secondary`) with a Ghost Border (10% opacity `outline-variant`).

### Bento Cards
*   **Styling:** Use `xl` (1.5rem) rounded corners.
*   **Content:** Forbid divider lines. Use vertical whitespace (32px+) or a shift to `surface_container_low` to separate text from imagery.

### The Wavy Footer
*   **Implementation:** A custom SVG path using `primary_container`. It must be asymmetrical. This serves as a "visual weight" that anchors the whimsical layout above it.

### Technical Info Labels
*   **Styling:** Use JetBrains Mono in `label-md`. Surround prices or "Open" statuses with a light Teal `secondary_container` background to make them look like punched-out labels.

---

## 6. Do’s and Don'ts

### Do:
*   **Use Intentional Asymmetry:** Let images of milkshakes or ice cream cones break out of their Bento Box containers.
*   **Apply the "Sticker" Shadow:** Give every card a subtle, soft lift so it feels like it’s sitting on the cream background.
*   **Contrast Typefaces:** Use JetBrains Mono for prices right next to Pacifico headers. The "Technical vs. Whimsical" contrast is the hallmark of this system.

---
## 7. Project-Specific Override: Dair-ee Delite Demo
*   **Menu Update:** Strictly replace all savory/hamburger imagery with:
1.  Artisan Gelato
2.  Shakes & Floats
3.  Ice Cream Cakes
4.  Hand-Dipped Cones.
*   **Navigation Logic:** This is a One-Pager. Map Header links (Menu, History, Gallery, Location) to section IDs (`#menu`, `#history`, etc.) using Alpine.js smooth-scrolling.
*   **Dynamic Assets:** Use the "Sticker Look" (Shadows + The Lift) for the cartoon ice cream character and the "70 Years" stamp. Ensure they "float" using a slow CSS `animate-bounce` (duration: 4s).
### Don’t:
*   **Don't Use Sharp Corners:** Every corner must have at least an `md` (0.75rem) radius. Sharp corners kill the "Diner" vibe.
*   **Don't Use Pure Black:** Use `on_surface` (#1B1D0E). It's a deep, warm charcoal that harmonizes with the cream and red.
*   **Don't Use Divider Lines:** If you need to separate content, use space. Lines make the design feel like a boring spreadsheet; space makes it feel like an editorial magazine.