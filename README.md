# 🚀 Saiket Systems Internship - Front-End Tasks

## Overview
This repository contains six front-end tasks completed as part of the **Saiket Systems Internship** by **Mariam Hassan**. Each task showcases essential front-end development skills using **HTML**, **CSS**, and **JavaScript**, with a focus on responsive design, interactivity, and modern web aesthetics. The tasks demonstrate proficiency in building user-friendly interfaces, animations, and dynamic web applications.

## 🔹 Project Structure
```
Saiket_Systems_Internship/
├── 1. Basic Blog Post Layout.html       # Blog post with scroll animations
├── 2. Build a Simple Quiz Application.html  # Interactive quiz app with audio feedback
├── 3. Clone a Webpage.html              # Product landing page with package selection
├── 4. Responsive Webpage Layout.html     # Dashboard layout for Zewail City portal
├── 5. Styling a Product Card.html        # E-commerce product card with cart functionality
├── 6. To-Do List App.html               # To-do list with media and audio recording
└── README.md                            # This file
```

## 🔹 Features
- 📝 **Blog Post Layout**: A modern blog post with fade-in animations and responsive design.
- ❓ **Quiz Application**: An interactive quiz with real-time scoring and audio feedback for win/lose scenarios.
- 🛍 **Product Landing Page**: A cloned webpage with package selection, smooth scrolling, and order form.
- 🖥 **Responsive Dashboard**: A portal layout with a sidebar, multiple sections, and responsive grid.
- 🛒 **Product Card**: An e-commerce product grid with cart and checkout functionality.
- 📌 **To-Do List App**: A task manager with support for text, media uploads, and audio recordings.

## 🔹 Requirements
- **Browser**: Any modern browser (Chrome, Firefox, Edge, etc.).
- **No Backend Required**: All tasks are static HTML files with embedded CSS and JavaScript.
- **Optional for VS Code**:
  - Install the **Markdown All in One** extension for a live preview of this README.
  - Use the **Live Server** extension to run the HTML files locally with hot reloading.

## 🔹 How to Run
Each task is a standalone HTML file. To view any task:
1. Clone or download this repository:
   ```bash
   git clone <repository-url>
   cd Saiket_Systems_Internship
   ```
2. Open the desired HTML file (e.g., `1. Basic Blog Post Layout.html`) in a browser by double-clicking it or using a local server:
   ```bash
   # Using VS Code Live Server
   right-click file > Open with Live Server
   ```
   OR
   ```bash
   # Using Python's simple HTTP server
   python -m http.server 8000
   ```
   Then, navigate to `http://localhost:8000` in your browser.

3. For the **To-Do List App** (`6. To-Do List App.html`), ensure your browser has microphone access for the audio recording feature.

## 🔹 Task Details

### 1. Basic Blog Post Layout
- **File**: `1. Basic Blog Post Layout.html`
- **Description**: A blog post about "5 Front-End Skills in 2025" with a sticky header, fade-in animations, and a dark theme. Responsive for mobile and desktop.
- **Features**:
  - Smooth scroll animations using `IntersectionObserver`.
  - Embedded CSS with media queries for responsiveness.
  - Hover effects on images and links.
- **How to Test**: Open in a browser and scroll to see fade-in effects.

### 2. Simple Quiz Application
- **File**: `2. Build a Simple Quiz Application.html`
- **Description**: A 10-question quiz app with radio-button answers, real-time scoring, and audio feedback for win/lose outcomes.
- **Features**:
  - Dynamic question rendering with JavaScript.
  - Audio playback for perfect (10/10) or low (<5/10) scores.
  - Animations for questions and results (fade-in, slide-in, bounce).
- **How to Test**: Answer questions, click "Next," and check the final score with audio feedback.

### 3. Clone a Webpage
- **File**: `3. Clone a Webpage.html`
- **Description**: A product landing page for "SmartGadget X1" with a sticky header, package selection, and an order form.
- **Features**:
  - Smooth scrolling to sections using JavaScript.
  - Responsive hero section and package grid.
  - Form validation with dynamic package selection.
  - Animations on scroll using `IntersectionObserver`.
- **How to Test**: Click package buttons, fill out the order form, and verify the confirmation message.

### 4. Responsive Webpage Layout
- **File**: `4. Responsive Webpage Layout.html`
- **Description**: A responsive dashboard for Zewail City Portal with a sidebar, multiple sections (Home, Profile, Tasks, Settings), and card-based content.
- **Features**:
  - CSS Grid for layout with responsive breakpoints.
  - Interactive sidebar navigation with active states.
  - Task manager with status buttons and settings form.
  - Hover effects and card animations.
- **How to Test**: Switch between sections via the sidebar and test responsiveness on different screen sizes.

### 5. Styling a Product Card
- **File**: `5. Styling a Product Card.html`
- **Description**: An e-commerce product grid with a cart and checkout system, featuring modern card designs.
- **Features**:
  - CSS Grid for product layout with hover effects.
  - Dynamic cart updates with total price calculation.
  - Checkout form with validation and success message.
  - Gradient buttons and animations.
- **How to Test**: Add products to the cart, view the total, and complete the checkout process.

### 6. To-Do List App
- **File**: `6. To-Do List App.html`
- **Description**: A task manager with support for text tasks, media uploads (images, videos, audio), and audio recordings.
- **Features**:
  - Task creation with optional media or audio recording.
  - Toggle tasks as done/undone and delete tasks.
  - Responsive design with a dark theme.
  - Browser `MediaRecorder` API for audio capture.
- **How to Test**: Add tasks with text or media, record audio (requires microphone permission), and manage tasks (mark done/delete).

## 🔹 Notes
- All tasks use modern CSS (Flexbox, Grid, CSS variables) and JavaScript (ES6+).
- External dependencies (e.g., Font Awesome, Google Fonts) are loaded via CDNs.
- The **To-Do List App** requires microphone access for recording; ensure browser permissions are enabled.
- No backend is required, but a local server (e.g., VS Code Live Server or Python’s HTTP server) is recommended for the best experience.

## 🔹 Tips
- Use a modern browser for optimal rendering of animations and media features.
- Test responsiveness by resizing the browser or using developer tools (mobile view).
- For the quiz app, ensure audio files load correctly (uses external Pixabay audio URLs).
- If the audio recorder fails, check browser microphone permissions or try a different browser.

## 🔹 Future Improvements
- Add local storage to persist tasks in the To-Do List App.
- Implement backend integration for the checkout form in the Product Card task.
- Enhance accessibility (ARIA labels, keyboard navigation) across all tasks.
- Add unit tests for JavaScript functionality using a framework like Jest.

## 🔹 Author
**Mariam Hassan** – Front-end developer and creator of all tasks, showcasing expertise in HTML, CSS, JavaScript, responsive design, and modern web development techniques.
