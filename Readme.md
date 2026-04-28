# 🎨 CSS Sidebar Mini Project

A responsive and modern sidebar navigation UI built using pure **HTML + CSS**. This project demonstrates how to create a sliding sidebar menu with smooth transitions and a clean glassmorphism design.

---

## 🚀 Features

* 📌 Fixed top navigation bar
* 📂 Sliding sidebar menu (toggle with checkbox hack)
* 🎯 Smooth animations and transitions
* 🌫️ Glassmorphism effect using `backdrop-filter`
* 📱 Responsive layout
* 🎨 Custom Google Fonts integration
* ⭐ Font Awesome icons

---

## 🛠️ Tech Stack

* HTML5
* CSS3 (Flexbox, Positioning, Transitions)
* Google Fonts
* Font Awesome

---


## ⚙️ How It Works

* Uses a hidden checkbox (`#check`) to control sidebar visibility
* When checked:

  * Sidebar slides in from the left
  * Menu icon disappears
  * Close icon appears
* Achieved using CSS sibling selector:

```css
#check:checked ~ .sidebar_menu {
  left: 0;
}
```

---

## 🎨 UI Highlights

* Fixed navbar at the top
* Fixed footer at the bottom
* Sidebar with:

  * Logo section
  * Navigation menu
  * Social media icons

---


## 💡 Learning Concepts

* CSS Positioning (`fixed`, `absolute`)
* Flexbox layout
* CSS transitions & hover effects
* Checkbox hack for interactivity
* Z-index layering

---

## 🔧 Future Improvements

* Add JavaScript for better control
* Make sidebar responsive for mobile devices
* Add active link highlighting
* Improve accessibility

---

## 👩‍💻 Author

**Dilpreet Kaur**
B.Tech CSE Student

---

⭐ If you like this project, consider giving it a star on GitHub!
