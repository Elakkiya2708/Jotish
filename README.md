# Employee Insights Dashboard

## Project Overview

This project is a high-performance Employee Insights Dashboard built using **HTML, TailwindCSS, React (CDN), Canvas API, and SVG**.

The application demonstrates:

* Secure authentication
* Virtualized data rendering for large datasets
* Camera-based identity verification
* Signature overlay using Canvas
* Image merging
* SVG data visualization

---

# Login Credentials

Username: testuser
Password: Test123

---

# Intentional Vulnerability

### Type

Performance Bug

### Location

VirtualizedGrid Component → Scroll Event Listener

### Description

The scroll listener attached to the virtualized list is **not throttled or debounced**.

```javascript
const handleScroll = (e) => setScrollTop(e.currentTarget.scrollTop);
```

### Why This Is a Bug

During rapid scrolling, this function triggers **very frequently**, causing repeated React re-renders. This can increase CPU usage and reduce performance.

### Why It Was Added

The assignment explicitly required an **intentional bug**. This bug demonstrates a **performance bottleneck scenario** commonly found in large applications.

---

# Virtualization Math Explanation

The Virtualized Grid renders only the rows visible in the viewport plus a small buffer.

Key variables:

itemHeight = 60px
windowHeight = 500px
buffer = 5 rows

## Start Index

```
startIndex = floor(scrollTop / itemHeight) - buffer
```

This calculates which row should be rendered first.

## End Index

```
endIndex = floor((scrollTop + windowHeight) / itemHeight) + buffer
```

This determines the last row visible in the viewport.

## Total List Height

```
totalHeight = numberOfItems × itemHeight
```

A large container is created to preserve the scrollbar size.

## Row Position

Each row is absolutely positioned:

```
top = (startIndex + index) × itemHeight
```

This ensures rows appear at the correct scroll position while only rendering a small subset of the dataset.

---

# Image Merging Logic

The identity verification step captures a photo and allows the user to draw a signature over it.

Steps:

1. The video stream is drawn onto a Canvas using:

```
ctx.drawImage(videoElement, 0, 0)
```

2. The user draws a signature on the same canvas using mouse events.

3. The final merged image is exported using:

```
canvas.toDataURL()
```

This produces a Base64 encoded image containing both the captured photo and the signature overlay.

---

# Features

Secure Login
Virtualized Grid (1000 records)
Camera Photo Capture
Signature Overlay
Image Merging
SVG Salary Chart

---

# Tech Stack

HTML
Tailwind CSS
React (CDN)
Canvas API
SVG

---

# How to Run

1. Download the repository
2. Open `index.html` in a browser
3. Login using the provided credentials

---
