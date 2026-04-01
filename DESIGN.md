# Design System Document: Editorial Heritage

## 1. Overview & Creative North Star
**Creative North Star: "The Agrarian Architect"**

This design system is not a template; it is a digital monograph. It bridges the generational soil of the Lachlan Valley (since 1880) with the precision of global logistics. To move beyond the "standard" agricultural website, we employ an **Editorial Heritage** aesthetic. This means prioritizing high-contrast typography scales, intentional asymmetry, and a sense of "physicality" in the digital space.

The layout should feel like a premium broadsheet or a custom-bound family ledger. We break the rigid grid by allowing imagery of machinery and landscapes to bleed off-canvas or overlap across surface containers, suggesting a story that is too expansive to be contained by a single box.

---

## 2. Colors & Surface Philosophy
The palette is rooted in the deep tonality of the earth, utilizing Material Design conventions to create a sophisticated, layered experience.

### The "No-Line" Rule
**Strict Mandate:** Prohibit the use of 1px solid borders for sectioning. Structural boundaries must be defined solely through background color shifts.
*   **Implementation:** Transition from a `surface` hero section directly into a `surface-container-low` section. Use the natural contrast between these tokens to guide the eye. Lines feel industrial and cheap; tonal shifts feel architectural and premium.

### Surface Hierarchy & Nesting
Treat the UI as a series of stacked, fine papers. 
*   **The Base:** Use `surface` (#fafaf5) for the primary canvas.
*   **The Inset:** Use `surface-container-low` (#f4f4ef) for secondary content blocks.
*   **The Highlight:** Use `surface-container-highest` (#e3e3de) for small, interactive elements or pull-quotes that need to "pop" forward.

### Glass & Gradient (The "Atmospheric" Rule)
To reflect the dust and light of the valley, utilize semi-transparent layers.
*   **Glassmorphism:** For navigation bars or floating action cards, use `surface` with an 80% opacity and a `24px` backdrop-blur. This keeps the design from feeling "heavy" despite the deep earth tones.
*   **Signature Textures:** Apply a subtle linear gradient to main CTAs using `primary` (#17341d) to `primary_container` (#2d4b32). This adds a "weighted" feel that solid hex codes cannot replicate.

---

## 3. Typography
The tension between the serif and sans-serif fonts defines the "Heritage vs. Modernity" brand pillars.

*   **Display & Headlines (Newsreader):** Use these for storytelling. The `display-lg` (3.5rem) should be used sparingly for "heroic" statements about history and legacy. The serif's organic curves mirror the landscape.
*   **Titles & Body (Work Sans):** Use Work Sans for all functional information. It provides a clean, "logistical" edge that speaks to 35 years of business experience.
*   **The "Captive" Label:** Use `label-md` in all-caps with a `0.05em` letter-spacing for metadata (e.g., dates, logistics specs). This mimics the stamping found on vintage shipping crates.

---

## 4. Elevation & Depth
In this system, depth is a result of light and shadow, not lines and boxes.

*   **The Layering Principle:** Achieve lift by stacking. Place a `surface_container_lowest` card (Pure White) on top of a `surface_container_low` (Light Grey-Beige) section. The delta in lightness creates a "natural" lift.
*   **Ambient Shadows:** For floating elements, use a shadow with a 40px blur and 6% opacity, tinted with `primary` (#17341d). This ensures the shadow feels like it belongs to the green-earth environment, not a generic grey void.
*   **The Ghost Border:** If a boundary is required for accessibility in input fields, use `outline_variant` (#c2c8bf) at **15% opacity**. It should be felt, not seen.

---

## 5. Components

### Buttons
*   **Primary:** `primary` background with `on_primary` text. Use `md` (0.375rem) roundedness. No borders.
*   **Secondary:** `secondary_container` background. These should feel like "leather" or "clay" accents against the forest green.
*   **Tertiary:** Text-only with a subtle `3px` underline on hover using the `surface_tint`.

### Cards & Lists
*   **The "No-Divider" Rule:** Forbid the use of horizontal lines between list items. Instead, use `spacing-4` (1.4rem) of vertical white space to separate thoughts.
*   **Editorial Cards:** Cards should not have shadows by default. Use a subtle background shift (`surface_container_high`) and high-end typography to denote the container.

### Input Fields
*   **Styling:** Use a "Minimalist Ledger" style. Only a bottom border of `outline` (#737971) at 30% opacity. Upon focus, the border transitions to `primary`.

### Navigation (The "Compass")
*   Use a wide, airy layout. Links should be in `label-md` with generous `spacing-6` between items. Incorporate a small, circular indicator in `secondary` to show the active page.

---

## 6. Do's and Don'ts

### Do:
*   **Embrace Asymmetry:** Place an image of a tractor or a logistics map off-center, allowing the `display-md` headline to overlap the image corner.
*   **Use Tonal Transitions:** Move from light (`surface`) to dark (`tertiary`) backgrounds to signal a shift from "History" to "Business Logistics."
*   **Respect the "Gutter":** Use `spacing-16` or `spacing-20` for section margins to give the content the "executive" breathing room it deserves.

### Don't:
*   **Don't use 100% Black:** Use `on_background` (#1a1c19) or `tertiary` (#1c313a). Pure black is too digital and harsh for an earth-toned system.
*   **Don't Over-Round:** Avoid `full` roundedness except for small chips. The `md` (0.375rem) and `lg` (0.5rem) corners provide a grounded, architectural feel.
*   **No Grid-Lock:** Don't feel forced to align everything to a center axis. A "flush left" editorial alignment is preferred for this brand's professional edge.