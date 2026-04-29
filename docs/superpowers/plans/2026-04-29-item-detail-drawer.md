# Item Detail Drawer Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement a bottom drawer that displays detailed information about a dish when a slide is tapped, including an inactivity timeout.

**Architecture:** Extend the existing single-file HTML structure with a hidden drawer component. Use JavaScript to manage state (open/closed), update content dynamically based on the active slide, and handle the 5-minute inactivity timer.

**Tech Stack:** HTML5, CSS3, Vanilla JavaScript.

---

### Task 1: Drawer HTML and CSS Structure

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add Drawer and Overlay HTML**

Add this at the end of the `<body>` but before `<script>`:
```html
<div class="drawer-overlay" id="drawer-overlay"></div>
<div class="drawer" id="drawer">
    <div class="drawer-handle"></div>
    <button class="drawer-close" id="drawer-close">&times;</button>
    <div class="drawer-content" id="drawer-content">
        <!-- Content will be injected via JS -->
    </div>
</div>
```

- [ ] **Step 2: Add CSS for Drawer and Overlay**

```css
<style>
    .drawer-overlay {
        position: fixed;
        top: 0;
        left: 0;
        width: 100vw;
        height: 100vh;
        background: rgba(0,0,0,0.7);
        opacity: 0;
        visibility: hidden;
        transition: 0.4s;
        z-index: 1000;
    }
    .drawer-overlay.active {
        opacity: 1;
        visibility: visible;
    }
    .drawer {
        position: fixed;
        bottom: 0;
        left: 0;
        width: 100vw;
        height: 80vh;
        background: #1a1a1a;
        color: white;
        border-radius: 40px 40px 0 0;
        transform: translateY(100%);
        transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
        z-index: 1001;
        padding: 6vh 8vw;
        overflow-y: auto;
    }
    .drawer.active {
        transform: translateY(0);
    }
    .drawer-handle {
        position: absolute;
        top: 2vh;
        left: 50%;
        transform: translateX(-50%);
        width: 10vw;
        height: 6px;
        background: rgba(255,255,255,0.2);
        border-radius: 3px;
    }
    .drawer-close {
        position: absolute;
        top: 3vh;
        right: 5vw;
        background: none;
        border: none;
        color: white;
        font-size: 8vmin;
        cursor: pointer;
    }
</style>
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add drawer and overlay structure"
```

### Task 2: Data Model and Dynamic Content

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Define Item Data in JavaScript**

Add this inside the `<script>` tag:
```javascript
const itemDetails = [
    {
        title: "Món ngon số 1",
        price: "150,000đ",
        ingredients: "Cá hồi tươi, Gạo Nhật, Rong biển, Sốt đặc biệt",
        story: "Món ăn được lấy cảm hứng từ vùng biển Hokkaido, mang đến hương vị tinh khiết và tươi mới của đại dương.",
        chef: "Đầu bếp Nguyễn Văn A - 15 năm kinh nghiệm món Nhật."
    },
    {
        title: "Món ngon số 2",
        price: "220,000đ",
        ingredients: "Bò Wagyu, Nấm Truffle, Măng tây",
        story: "Sự kết hợp hoàn hảo giữa thịt bò thượng hạng và hương thơm nồng nàn của nấm rừng.",
        chef: "Đầu bếp Trần Thị B - Chuyên gia ẩm thực Fusion."
    },
    // Add for items 3, 4, 5 similarly
    { title: "Món ngon số 3", price: "180,000đ", ingredients: "Tôm hùm, Bơ tỏi, Chanh vàng", story: "Hương vị béo ngậy của tôm hùm hòa quyện cùng sốt bơ tỏi đặc trưng.", chef: "Đầu bếp Lê Văn C" },
    { title: "Món ngon số 4", price: "120,000đ", ingredients: "Gà ta, Thảo mộc, Mật ong", story: "Món gà nướng thảo mộc truyền thống với lớp da giòn rụm thơm lừng.", chef: "Đầu bếp Phạm Văn D" },
    { title: "Món ngon số 5", price: "95,000đ", ingredients: "Rau củ hữu cơ, Sốt mè rang", story: "Món salad tươi mát dành cho những thực khách yêu thích sự nhẹ nhàng.", chef: "Đầu bếp Hoàng Thị E" }
];
```

- [ ] **Step 2: Add Content Styling**

```css
<style>
    .detail-price {
        font-size: 6vmin;
        color: #ffcc00;
        margin-bottom: 4vh;
        font-weight: bold;
    }
    .detail-section {
        margin-bottom: 5vh;
    }
    .detail-section h3 {
        font-size: 4vmin;
        text-transform: uppercase;
        color: rgba(255,255,255,0.5);
        margin-bottom: 1.5vh;
        letter-spacing: 1px;
    }
    .detail-section p {
        font-size: 3vmin;
        line-height: 1.6;
        opacity: 0.9;
    }
</style>
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: define item data and detail styles"
```

### Task 3: Drawer Logic (Open/Close/Pause)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Implement Toggle Logic in JS**

```javascript
const drawer = document.getElementById('drawer');
const overlay = document.getElementById('drawer-overlay');
const closeBtn = document.getElementById('drawer-close');
const drawerContent = document.getElementById('drawer-content');
let isDrawerOpen = false;

function openDrawer() {
    isDrawerOpen = true;
    const data = itemDetails[currentIndex];
    drawerContent.innerHTML = `
        <h1 style="font-size: 8vmin; margin-bottom: 1vh;">${data.title}</h1>
        <div class="detail-price">${data.price}</div>
        <div class="detail-section">
            <h3>Nguyên liệu</h3>
            <p>${data.ingredients}</p>
        </div>
        <div class="detail-section">
            <h3>Câu chuyện</h3>
            <p>${data.story}</p>
        </div>
        <div class="detail-section">
            <h3>Đầu bếp</h3>
            <p>${data.chef}</p>
        </div>
    `;
    
    drawer.classList.add('active');
    overlay.classList.add('active');
    clearInterval(autoplay); // Pause autoplay
    startInactivityTimer();
}

function closeDrawer() {
    isDrawerOpen = false;
    drawer.classList.remove('active');
    overlay.classList.remove('active');
    resetAutoplay(); // Resume autoplay
    stopInactivityTimer();
}

// Event Listeners
document.querySelectorAll('.slide').forEach(slide => {
    slide.onclick = openDrawer;
});

closeBtn.onclick = closeDrawer;
overlay.onclick = closeDrawer;
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: implement drawer toggle and autoplay pause"
```

### Task 4: Inactivity Timeout (5 Minutes)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Implement Inactivity Timer**

```javascript
let inactivityTimer;
const TIMEOUT_DURATION = 5 * 60 * 1000; // 5 minutes

function startInactivityTimer() {
    stopInactivityTimer();
    inactivityTimer = setTimeout(() => {
        if (isDrawerOpen) closeDrawer();
    }, TIMEOUT_DURATION);
}

function stopInactivityTimer() {
    clearTimeout(inactivityTimer);
}

// Reset timer on any touch inside the drawer
drawer.addEventListener('touchstart', startInactivityTimer);
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: implement 5-minute inactivity timeout"
```

### Task 5: Final Refinement

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Disable swipe while drawer is open**

Update `handleGesture`:
```javascript
function handleGesture() {
    if (isDrawerOpen) return; // Prevent swipe when drawer is open
    // ... rest of swipe logic
}
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "fix: disable swipe gesture when drawer is open"
```
