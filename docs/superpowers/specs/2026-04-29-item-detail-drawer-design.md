# Design Spec - Item Detail Drawer

## 1. Overview
An interactive "Bottom Drawer" for the Carousel Menu Signage. It provides in-depth information about a dish when a user taps on the slide. This feature enhances engagement and provides detailed menu information.

## 2. UI/UX Design
- **Trigger:** Tapping anywhere on the active slide.
- **Component:** A drawer that slides up from the bottom, covering approximately 80% of the screen height.
- **Content Sections:**
    - **Header:** Title and Price (large, prominent).
    - **Ingredients:** Icon-based or clean list of main components.
    - **Story:** A short, engaging paragraph about the dish's origin or inspiration.
    - **Chef Info:** Small section with chef's name/photo or a "Chef's Recommendation" badge.
- **Visuals:** 
    - Semi-transparent dark backdrop (overlay) behind the drawer.
    - Rounded top corners for the drawer (modern mobile feel).
    - Smooth slide-up/down animation.

## 3. Interaction Logic
- **Carousel Pause:** When the drawer is open, the automatic slide transition MUST pause.
- **Close Mechanisms:**
    - A "Close" button (X) at the top right of the drawer.
    - Tapping the overlay area above the drawer.
- **Inactivity Timeout:** 
    - If there is no user interaction (touch) for **5 minutes** while the drawer is open, the drawer must automatically close.
    - Once closed, the carousel autoplay resumes.

## 4. Technical Implementation
- **State Management:** A global `isDrawerOpen` flag.
- **Timer:** `setTimeout` or `setInterval` to track the 5-minute inactivity period, reset on any touch inside the drawer.
- **DOM:** A single `#drawer` element injected or toggled in `index.html`.
- **Responsive:** Drawer height and font sizes use `vh`/`vmin` to maintain consistency across resolutions.

## 5. Verification Plan
- **Trigger Test:** Tap slide -> Drawer opens -> Autoplay stops.
- **Manual Close:** Tap 'X' or backdrop -> Drawer closes -> Autoplay resumes.
- **Timeout Test:** Open drawer -> Wait (shortened for testing) -> Drawer closes automatically.
- **Data Check:** Ensure correct details (Price/Story) are shown for the specific slide that was tapped.
