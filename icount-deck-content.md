# iCount: Flutter Migration — Deck Content
### 6 slides · Trinetix Design Leadership

---

## SLIDE 01 — Flutter and Material Design 3

**Title:** Flutter and Material Design 3
**Subtitle:** The framework and its design system.

**Left column — Flutter**

Google's open-source framework for building mobile apps. One codebase compiles natively for iOS and Android. iCount is migrating to Flutter to eliminate platform divergence, accelerate release cycles, and align on a single component library.

**Right column — Material Design 3**

M3 is the component library bundled into Flutter. It defines the behavior, layout, and visual specification of every UI component the framework ships.

**Full width — bottom**

Migrating to Flutter means adopting M3. The two ship as one package. M3 is a technical consequence of the framework selection.

---

## SLIDE 02 — What Material 3 Specifies

**Title:** What Material 3 specifies
**Subtitle:** Four areas with documented component behavior. This is what the Flutter SDK ships by default.

**Block 1 — Navigation components**
*App Bar · Navigation Drawer · Tab Bar*

M3 maps each navigation component to a specific use case. Top App Bar carries screen-level context and actions. Tab Bar switches between peer content within a screen. Navigation Drawer serves apps with multiple top-level sections. Each component has a defined position, height, and scroll behavior.

**Block 2 — UI components**
*Buttons · Cards · Chips · Lists · Dialogs · Sheets*

Every component ships with a defined visual spec, interaction states, and minimum touch target of 48×48dp. Cards have three variants — elevated, filled, outlined — with specified elevation and container color. Buttons have four types with a defined priority hierarchy. These come from the Flutter SDK as-is.

**Block 3 — Accessibility standards**
*Touch targets · Contrast ratios · Focus behavior*

M3 enforces WCAG-aligned contrast ratios through its color system. Minimum touch target size is 48×48dp across all interactive elements. Focus states, screen reader behavior, and keyboard navigation are built into each component at the SDK level.

**Block 4 — Layout and spacing**
*Window size classes · Margins · Component placement*

M3 defines three window size classes — compact (phones), medium (large phones and small tablets), expanded (tablets). Each class specifies which navigation component applies, margin widths, and how content regions reflow. This is the framework's adaptive layout contract.

---

## SLIDE 03 — Impact Model (Workspace screen)

**Title:** How M3 principles map to this screen
**Subtitle:** Every structural change is traceable to a Flutter/M3 specification.

*Left: Workspace phone mockup. Right: five annotations.*

**Top App Bar → Navigation components**
Center-aligned App Bar for top-level screens. Hamburger icon triggers the Navigation Drawer — the M3-specified gesture for this component pair.

**Attention slider → UI components / Cards**
M3 Cards are action surfaces with defined CTA placement. Assignments requiring action are promoted here — the card carries a primary button, status chip, and counters as specified by the component.

**Project cards → UI components / Chips**
Filter Chips replace raw numeric counts. "3 returned" and "12 awaiting review" communicate required action — this is the M3 Chip component used as intended for status labeling.

**Toolbar (bottom) → Layout and spacing / Accessibility**
M3 places primary actions within thumb reach on compact window size class. On devices 6.1" and larger, top-of-screen controls fall outside the comfortable reach zone. The toolbar position follows the M3 layout contract for compact screens.

**Color and branding → M3 color system**
M3 dynamic color generates a full scheme from a single seed hex. The Deloitte green seeds the palette — the gradient in the top zone is the M3 primary color role applied to the App Bar container.

---

## SLIDE 04 — Home Screen: Before and After

**Title:** Home screen: before and after
**Subtitle:** Two separate drill-downs collapsed into one workspace screen.

**Before — Native iOS-style drill-down**

- Screen 1: project list. User must navigate into each project to find any assignment.
- Screen 2: flat assignment list. Status as plain text, no action available at this level.
- Two navigations required to reach a single task.

**After — M3 Workspace**

- Assignments requiring action surface at the top as M3 Cards with primary CTA — no drill-down required.
- Projects display M3 Filter Chips showing status: "3 returned", "12 awaiting review". Action state is visible without opening the project.
- Search and filter sit at the bottom — M3 layout contract for compact screen class places primary controls at thumb height.

**Footnote:**
M3 Cards are defined as action surfaces. CTAs, status, and counters are specified components of the card anatomy.

---

## SLIDE 05 — Assignment View: Before and After

**Title:** Assignment view: before and after
**Subtitle:** Data overload reorganized into two focused modes using M3 Tab Bar.

**Before — Single scroll, buried tabs**

- Summary tab contains a full data breakdown — inventory types, sub-totals, progress rings — with no visual hierarchy.
- Sheet/Floor toggle placed at the top in a low-contrast secondary tab with no clear labeling for new users.
- Primary CTA ("Submit for review") sits at the bottom of the full scroll.

**After — M3 Tab Bar + contextual toolbar**

- M3 primary Tab Bar splits the view into Summary and Selections — two distinct contexts, each with a single clear purpose.
- Primary CTA pinned below the header on both tabs — M3 specifies the most important action remains visible without scrolling.
- Bottom toolbar is contextual: comment input on Summary, Search / Filter / Sort / Add on Selections. M3 toolbar component changes its action set based on the active context.

**Footnote:**
M3 Tab Bar specification: tabs organize peer-level content within a single screen. The toolbar carries context-relevant actions at reach.

---

## SLIDE 06 — Scope of UI Impact

**Title:** Scope of UI impact
**Subtitle:** What changes, and what stays outside the scope of this work.

**Left column — What changes**

Visual components replace their native equivalents. Navigation structure follows M3 specifications for the compact window size class. Layout reflows where M3 adaptive contract requires it. Branding applies through the M3 color system using the Deloitte seed color.

**Right column — What stays**

All business logic, data models, and API contracts remain unchanged. User roles, assignment states, and workflow rules are unchanged. Screen structure maps 1-to-1 with existing flows — no new screens, no removed features. The underlying product behavior is the same; the component layer is what migrates.

**Full width — bottom**

Every UI decision shown in this deck is driven by the M3 specification or the Flutter adaptive layout contract — and can be referenced against the Material Design 3 documentation directly.
