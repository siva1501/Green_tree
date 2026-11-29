# Green Trees Initiative

A creative web project designed to showcase interactive HTML and CSS techniques.

## Overview

Green Trees Initiative is a platform to experiment with modern web design principles, focusing on engaging user interfaces and sustainable coding practices.

## Repository

🔗 [View the project on GitHub](https://github.com/siva1501/Green_tree)

## Setup Instructions

1. **View the live site**
   - [Click here to view the website](https://agent-6b0c516558b38c0ac82454bd--green-tree-d1h7.netlify.app/aboutus)

2. **Clone the repository**

   ```bash
   git clone https://github.com/siva1501/Green_tree.git green_tree_project
   ```

3. **Enter the project folder**

   ```bash
   cd green_tree_project/src
   ```

4. **Launch the site**
   - Open `index.html` in any web browser to start exploring.

## Project Layout

```
green_tree_project/
├── src/
│   ├── index.html
│   ├── donate.html
│   ├── aboutus.html
│   └── assets/
│       ├── css/
│       │   ├── donate_structure.css
│       │   ├── aboutus.css
│       │   ├── fonts.css
│       │   └── index.css
│       ├── fonts/
│       │   └── FloodStdfont.ttf
│       └── images/
│           ├── home/
│           ├── about/
│           └── donate/
├── .gitignore
└── README.md
```

## Development Guidelines

- **Modular CSS:** Use `donate_structure.css` for layout and positioning, and `donate_styles.css` for visual design elements such as colors and fonts (both live in the `css` folder).
- **Page Isolation:** Keep separate HTML files, such as `index.html` and `donate.html`, for distinct page content.
- **Asset Organization:** Store font files in the `fonts` directory (e.g., `FloodStdfont.ttf`) and image assets in `images/` with subfolders like `about`, `donate`, and `home`.
- **Code Documentation:** Add inline comments (e.g., `<!-- Main Content -->`) to clarify HTML and CSS sections.
- **Optimization:** Compress images in the `images` subfolders and minify CSS files for improved performance.
- **Cross-Platform Testing:** Ensure compatibility across various browsers and devices.

## Contribution Guide

1. Fork the repository to your GitHub account.
2. Create a new branch for your feature:

   ```bash
   git checkout -b feature-name
   ```

3. Make your changes and commit:

   ```bash
   git commit -m "Add feature-name"
   ```

4. Push to your branch:

   ```bash
   git push origin feature-name
   ```

5. Submit a pull request for review.