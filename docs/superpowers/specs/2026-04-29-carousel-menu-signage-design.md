# Design Spec - Carousel Menu Signage (1080x1920)

## 1. Overview
A full-screen, automated carousel menu for digital signage, optimized for 1080x1920 portrait displays. It features automatic slide transitions, touch-based swipe interaction, and high-visibility typography for food advertising.

## 2. Technical Stack
- **Languages:** HTML5, CSS3, JavaScript (ES6+).
- **Frameworks:** None (Pure Vanilla implementation for stability).
- **Target Resolution:** 1080px (Width) x 1920px (Height).

## 3. UI/UX Design
- **Layout:** Full-screen imagery (1.jpg to 5.jpg).
- **Image Handling:** `object-fit: cover` to ensure no gaps or distortion.
- **Visual Overlay:** A subtle bottom-up gradient (linear-gradient) to ensure text readability regardless of image brightness.
- **Typography:** 
    - Heading: Large, bold sans-serif font for titles.
    - Description: Medium, clean sans-serif for item details.
- **Indicators:** Minimalist dots at the bottom to indicate current progress.
- **Navigation:** Buttons are hidden by default to prioritize the visual content.

## 4. Interaction & Logic
- **Autoplay:**
    - Slide duration: 6 seconds.
    - Infinite loop (5 -> 1).
- **Touch/Swipe:**
    - Support for horizontal swipes (Left/Right) to navigate.
    - Swipe distance threshold: 50px.
- **Animations:**
    - Smooth hardware-accelerated transitions (transform: translateX) for the slide effect.
    - Fade-in effect for the text content when a new slide arrives.

## 5. File Structure
- `index.html`: Contains all HTML, CSS, and JS.
- Assets: `1.jpg`, `2.jpg`, `3.jpg`, `4.jpg`, `5.jpg` (local files).

## 6. Verification Plan
- **Resolution Check:** Verify layout on a 1080x1920 viewport.
- **Functional Test:** Verify autoplay loops correctly.
- **Interaction Test:** Simulate touch swipes to ensure responsive navigation.
- **Visual Audit:** Ensure text is readable on all 5 provided images.
