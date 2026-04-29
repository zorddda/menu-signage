# Carousel Menu Signage Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a full-screen, automated, and touch-responsive carousel menu for 1080x1920 signage using images 1.jpg to 5.jpg.

**Architecture:** A single-file HTML/CSS/JS application for maximum reliability on signage hardware. Uses hardware-accelerated CSS transitions for sliding and a lightweight JS loop for autoplay and touch handling.

**Tech Stack:** HTML5, CSS3, Vanilla JavaScript.

---

### Task 1: Basic HTML Structure and Reset

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create index.html with base structure and reset styles**

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Menu Carousel Signage</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: sans-serif;
        }
        body {
            overflow: hidden;
            background: #000;
            width: 1080px;
            height: 1920px;
        }
    </style>
</head>
<body>
    <div id="app"></div>
</body>
</html>
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: initial html structure"
```

### Task 2: Carousel Layout and Images

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add Carousel HTML and CSS**

```html
<!-- Inside body -->
<div class="carousel-container">
    <div class="carousel-inner" id="carousel-inner">
        <div class="slide"><img src="1.jpg" alt="Dish 1"></div>
        <div class="slide"><img src="2.jpg" alt="Dish 2"></div>
        <div class="slide"><img src="3.jpg" alt="Dish 3"></div>
        <div class="slide"><img src="4.jpg" alt="Dish 4"></div>
        <div class="slide"><img src="5.jpg" alt="Dish 5"></div>
    </div>
</div>

<style>
    /* Add to existing style */
    .carousel-container {
        width: 100%;
        height: 100%;
        position: relative;
    }
    .carousel-inner {
        display: flex;
        width: 500%;
        height: 100%;
        transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
    }
    .slide {
        width: 1080px;
        height: 1920px;
        flex-shrink: 0;
        position: relative;
    }
    .slide img {
        width: 100%;
        height: 100%;
        object-fit: cover;
    }
</style>
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: add carousel layout and images"
```

### Task 3: Visual Overlay and Typography

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add Overlay and Content to each slide**

```html
<!-- Inside each .slide -->
<div class="slide">
    <img src="1.jpg" alt="Dish 1">
    <div class="overlay"></div>
    <div class="content">
        <h1>Món ngon số 1</h1>
        <p>Hương vị đặc trưng, nguyên liệu tươi ngon mỗi ngày.</p>
    </div>
</div>
<!-- Repeat for all 5 slides with corresponding text -->
```

- [ ] **Step 2: Add CSS for Overlay and Content**

```css
<style>
    .overlay {
        position: absolute;
        bottom: 0;
        left: 0;
        width: 100%;
        height: 40%;
        background: linear-gradient(to top, rgba(0,0,0,0.9), transparent);
    }
    .content {
        position: absolute;
        bottom: 120px;
        left: 60px;
        right: 60px;
        color: white;
    }
    .content h1 {
        font-size: 80px;
        margin-bottom: 20px;
        text-transform: uppercase;
        letter-spacing: 2px;
    }
    .content p {
        font-size: 36px;
        line-height: 1.4;
        opacity: 0.9;
    }
</style>
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add visual overlay and high-visibility typography"
```

### Task 4: Autoplay and Dots Navigation

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add Dots HTML**

```html
<div class="dots-container" id="dots-container"></div>
```

- [ ] **Step 2: Add JavaScript for Autoplay and Dots**

```html
<script>
    let currentIndex = 0;
    const totalSlides = 5;
    const inner = document.getElementById('carousel-inner');
    const dotsContainer = document.getElementById('dots-container');

    // Create dots
    for (let i = 0; i < totalSlides; i++) {
        const dot = document.createElement('div');
        dot.className = 'dot' + (i === 0 ? ' active' : '');
        dot.onclick = () => goToSlide(i);
        dotsContainer.appendChild(dot);
    }

    function updateCarousel() {
        inner.style.transform = `translateX(-${currentIndex * 1080}px)`;
        document.querySelectorAll('.dot').forEach((dot, index) => {
            dot.classList.toggle('active', index === currentIndex);
        });
    }

    function nextSlide() {
        currentIndex = (currentIndex + 1) % totalSlides;
        updateCarousel();
    }

    function goToSlide(index) {
        currentIndex = index;
        updateCarousel();
        resetAutoplay();
    }

    let autoplay = setInterval(nextSlide, 6000);

    function resetAutoplay() {
        clearInterval(autoplay);
        autoplay = setInterval(nextSlide, 6000);
    }
</script>
```

- [ ] **Step 3: Add Dots CSS**

```css
<style>
    .dots-container {
        position: absolute;
        bottom: 50px;
        left: 0;
        width: 100%;
        display: flex;
        justify-content: center;
        gap: 15px;
    }
    .dot {
        width: 15px;
        height: 15px;
        border-radius: 50%;
        background: rgba(255,255,255,0.4);
        cursor: pointer;
        transition: 0.3s;
    }
    .dot.active {
        width: 40px;
        border-radius: 10px;
        background: white;
    }
</style>
```

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: implement autoplay and dots indicator"
```

### Task 5: Touch Swipe Interaction

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add Touch Events to JavaScript**

```javascript
<script>
    // Add inside existing <script>
    let touchStartX = 0;
    let touchEndX = 0;

    document.addEventListener('touchstart', e => {
        touchStartX = e.changedTouches[0].screenX;
    }, false);

    document.addEventListener('touchend', e => {
        touchEndX = e.changedTouches[0].screenX;
        handleGesture();
    }, false);

    function handleGesture() {
        if (touchEndX < touchStartX - 50) {
            // Swipe Left -> Next
            nextSlide();
            resetAutoplay();
        }
        if (touchEndX > touchStartX + 50) {
            // Swipe Right -> Prev
            currentIndex = (currentIndex - 1 + totalSlides) % totalSlides;
            updateCarousel();
            resetAutoplay();
        }
    }
</script>
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: add touch swipe support"
```

### Task 6: Final Polish and Scaling

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add scaling for different viewports (for testing on desktop)**

```css
<style>
    /* Wrap existing styles in a scaling container if needed, 
       but for signage we usually stick to fixed 1080x1920.
       Adding a transform scale for previewing on smaller screens. */
    @media (max-height: 1919px), (max-width: 1079px) {
        body {
            display: flex;
            align-items: center;
            justify-content: center;
            height: 100vh;
            width: 100vw;
            background: #222;
        }
        .carousel-container {
            width: 1080px;
            height: 1920px;
            transform: scale(0.4); /* Scale down for desktop viewing */
            transform-origin: center;
            box-shadow: 0 0 50px rgba(0,0,0,0.5);
        }
    }
</style>
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "style: add preview scaling for non-signage screens"
```
