 --- 

## 🌸 Flower Shop Website — README

### 📄 Project Description

This is a static, front-end website for a fictional **flower shop** built using **HTML and CSS**. It features multiple sections such as:

* Home
* About
* Products
* Icons / Features
* Reviews
* Contact
* Footer

The website is now **fully responsive**, adapting smoothly across various screen sizes (desktops, tablets, and mobile phones).

---

### 🛠️ Technologies Used

* **HTML5**
* **CSS3**
* **Responsive Web Design (Media Queries)**
* **Font Awesome (for icons)**

---

### ✅ Features

* Sticky header with navigation links
* Hero/home section with a background image and call-to-action
* About section with embedded video
* Product cards
* Customer review section
* Contact form
* Responsive layout
* Smooth scrolling

---

### 📱 Responsive Changes Made

#### 1. ✅ **HTML Updates**

* **Added Meta Viewport Tag**:

  ```html
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  ```

  > This ensures the site scales correctly on smaller screens.

* **Added Responsive Navigation Toggler**:

  ```html
  <input type="checkbox" id="toggler">
  <label for="toggler" class="fas fa-bars"></label>
  ```

  > A hamburger menu appears on smaller screens to toggle the navigation bar.

---

#### 2. ✅ **CSS Changes for Responsiveness**

##### 📏 Base Adjustments

* Used **relative units** like `rem` instead of `px` for scalability.
* Ensured images and videos are set to `width: 100%` for fluid scaling.

##### 📱 Media Queries Added:

##### `@media (max-width: 991px)`

* Reduced root font size to 55%.
* Adjusted `section` padding and `header` padding.
* Adjusted `.home` background position.

##### `@media (max-width: 768px)`

* Enabled responsive menu:

  * Showed hamburger (`.fa-bars`)
  * Hid `.navbar` by default
  * Displayed `.navbar` when checkbox is checked
* Changed layout of `.icons_container`, `.card_container`, `.contact .row` to vertical using `flex-direction: column`.

##### `@media (max-width: 450px)`

* Further reduced font sizes for headings and hero text.
* Optimized content display for small mobile devices.

---

### 🔄 Layout Adaptations Summary

| Screen Width | Layout Behavior                                     |
| ------------ | --------------------------------------------------- |
| > 991px      | Full desktop layout with horizontal navbar          |
| ≤ 991px      | Shrinks font sizes and padding for tablets          |
| ≤ 768px      | Converts navbar to collapsible hamburger menu       |
| ≤ 450px      | Stacks all elements vertically, smaller text/images |

---

### 📂 File Structure

```
flower-shop/
├── index.html
├── style.css
└── README.md
```

---

### 🚀 How to Run

1. Clone the repository or download the files.
2. Open `index.html` in any modern web browser.

---

### ✨ Future Improvements

* Add JavaScript interactivity (e.g., animations, form validation)
* Connect contact form to a backend service like Formspree
* Add e-commerce functionality with a cart system

---

### 🙌 Acknowledgments

* Icons by [Font Awesome](https://fontawesome.com/)
* Stock images from royalty-free sources (e.g., Unsplash or Pexels)

---
 