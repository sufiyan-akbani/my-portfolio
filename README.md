# Sufiyan Akbani — Personal Portfolio

A responsive, single-page personal portfolio website showcasing frontend development skills, projects, services, client work, and professional experience.

🌐 **Live Demo:** [https://sufiyan-akbani-portfolio.netlify.app/](https://sufiyan-akbani-portfolio.netlify.app/)

---

## ✨ Features

* **Responsive Design:** Built with Bootstrap and custom responsive stylesheets (`responsive.css`) for seamless viewing across desktop, tablet, and mobile viewports.
* **Dark & Light Mode Support:** Dedicated dark theme styling (`dark.css`) with adaptive visual assets and icons.
* **Interactive Project Showcase:** Filterable portfolio gallery powered by MixItUp (`mixitup.min.js`) with lightbox previews via Fancybox (`jquery.fancybox.min.js`) and 3D tilt hover effects (`tilt.jquery.js`).
* **Smooth Animations & Carousels:** Interactive sliders powered by Slick (`slick.min.js`) and smooth transitions driven by TweenMax (`tweenmax.min.js`).
* **Downloadable Resume:** Direct access to the latest resume (`Resume_Sufiyan_Akbani_Frontend_Developer.pdf`).
* **Custom Typography & Icons:** Bundled Poppins and Quicksand font families alongside FontAwesome icons.

---

## 🛠️ Tech Stack

* **Markup & Styling:** HTML5, CSS3, Bootstrap
* **JavaScript & Libraries:** jQuery 3.7.1, MixItUp, Fancybox, Slick Carousel, Tilt.js, TweenMax (GSAP), FontAwesome
* **Fonts:** Poppins, Quicksand
* **Deployment:** Netlify

---

## 📂 Project Structure

```text
my-portfolio-main/
├── index.html                  # Main single-page portfolio entry point
├── README.md                   # Project documentation
└── assets/
    ├── css/
    │   ├── style.css           # Core custom styles
    │   ├── dark.css            # Dark theme overrides
    │   ├── responsive.css      # Media queries & mobile responsiveness
    │   └── plugins/            # Bootstrap, Fancybox, and Slick stylesheets
    ├── fonts/
    │   ├── poppins/            # Poppins font weights
    │   └── quicksand/          # Quicksand font weights
    ├── img/
    │   ├── blog/               # Blog section imagery
    │   ├── clients/            # Client logos (light & dark variants)
    │   ├── designs/            # Decorative UI assets & scroll indicators
    │   ├── favicon/            # Site favicon
    │   ├── hero/               # Profile picture
    │   ├── icons/              # UI icons
    │   ├── portfolio/          # Project thumbnails & full-size previews
    │   └── service/            # Service section icons
    ├── js/
    │   ├── script.js           # Custom UI interactions & plugin initializations
    │   └── vendor/             # jQuery, Bootstrap, MixItUp, Fancybox, Slick, Tilt, TweenMax
    └── resume/
        └── Resume_Sufiyan_Akbani_Frontend_Developer.pdf
