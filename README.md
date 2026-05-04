# 🏌️ Sidcup Family Golf - Website Clone

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=for-the-badge&logo=greensock&logoColor=black)

## 📌 Project Overview

A pixel-perfect front-end clone of the **Sidcup Family Golf** website, 
built to demonstrate advanced CSS animations, scroll-based interactions, 
and modern JavaScript techniques. This project showcases proficiency in 
creating visually engaging and interactive web experiences without any 
frontend framework.

## 🌐 Live Demo

👉 [View Live Project](https://golf-club-project-ten.vercel.app/) <!-- Add your Vercel/Netlify link here -->
 

## ✨ Features

- 🎯 **Custom Animated Cursor** — Smooth cursor with blur effect that 
  follows mouse movement
- 📜 **Infinite Scrolling Text** — Auto-scrolling marquee text animation
- 🃏 **3D Card Hover Effects** — Cards rotate in 3D on hover with 
  overlay reveal
- 📍 **Scroll-triggered Animations** — Elements animate as user scrolls 
  using GSAP ScrollTrigger
- 🎨 **Fixed Video Background** — Full screen looping background video
- 📱 **Responsive Layout** — Works across different screen sizes
- 🔢 **Smooth Navigation** — Fixed navbar with scroll-based 
  background transition

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Page structure and semantics |
| CSS3 | Styling, animations, and layout |
| Vanilla JavaScript | DOM manipulation and interactions |
| GSAP 3 | Professional scroll animations |
| GSAP ScrollTrigger | Trigger animations on scroll |
| RemixIcon | Icon library |

## 🚀 Getting Started

### Prerequisites
- Any modern web browser
- No installations required

### Installation

1. Clone the repository
```bash
git clone https://github.com/yourusername/sidcup-golf-clone.git
```

2. Navigate to project folder
```bash
cd sidcup-golf-clone
```

3. Open in browser
```bash
# Simply open index.html in your browser
# Or use Live Server extension in VS Code
```

## 📁 Project Structure
sidcup-golf-clone/
│
├── index.html          # Main HTML file
├── style.css           # All styles and animations
├── index.js            # JavaScript and GSAP animations
│
├── img/                # Images and assets
│   ├── logo-white.svg
│   ├── home-toptracer.avif
│   ├── card2.avif
│   ├── card3.avif
│   └── ...
│
└── README.md           # Project documentation

## 🎯 Key Learning Outcomes

Building this project demonstrated:

- **GSAP Animation Library** — Professional grade animations used by 
  top companies worldwide
- **ScrollTrigger Plugin** — Creating scroll-based storytelling 
  experiences
- **CSS Custom Properties** — Using variables for consistent theming
- **Vanilla JS DOM Manipulation** — Without relying on frameworks
- **Performance Optimization** — Smooth 60fps animations
- **UI/UX Principles** — Recreating a professional commercial website

## 💡 Animations Breakdown

### Cursor Animation
```javascript
document.addEventListener("mousemove", function(dets) {
    crsr.style.left = dets.x + 12 + "px"
    crsr.style.top = dets.y + 7 + "px"
    cblur.style.left = dets.x - 200 + "px"
    cblur.style.top = dets.y - 200 + "px"
})
```

### GSAP Scroll Animation Example
```javascript
gsap.to("#nav", {
    backgroundColor: "#000",
    height: "80px",
    duration: 0.5,
    scrollTrigger: {
        trigger: "#nav",
        scroller: "body",
        start: "top -10%",
        end: "top -11%",
        scrub: 2
    }
})
```

## 🔮 Future Improvements

- [ ] Add mobile hamburger menu
- [ ] Improve mobile responsiveness
- [ ] Add booking form functionality
- [ ] Add more page sections
- [ ] Optimize images for faster loading

## 👩‍💻 About the Developer

**[Palwasha  ]**
Final Year Software Engineering Student passionate about building 
visually impressive and technically strong web experiences.

- 🌐 Portfolio: [your-portfolio-link]
- 💼 LinkedIn: [[your-linkedin-link](https://www.linkedin.com/in/palwasha-khan2201/)] 

## 📄 License

This project is built for **educational purposes only** as a UI/UX 
and animation learning exercise. All design credits go to 
[Sidcup Family Golf](https://www.sidcupfamilygolf.com/).

---

⭐ If you found this project helpful, please give it a star!
