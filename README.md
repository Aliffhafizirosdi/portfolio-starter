# Developer Portfolio Starter

A clean, modern, and highly customizable portfolio template built strictly with HTML, CSS, and Vanilla JavaScript. Designed for developers who want a stunning personal website without the overhead of heavy frameworks like React or Next.js.

## Features

- **Zero Dependencies:** Pure HTML/CSS/JS. No npm, no build steps, no complex configuration.
- **Dark/Light Mode:** Includes an elegant, smooth-transitioning dark and light theme toggle built right in.
- **Scroll Animations:** Beautiful fade-in reveal animations powered by the `IntersectionObserver` API.
- **Fully Responsive:** Layout adapts perfectly to desktops, tablets, and mobile devices using modern CSS Flexbox and Grid.
- **SEO Friendly:** Clean, semantic HTML structure that's easy for web crawlers to read.

## Getting Started

1. Clone or download this repository
2. Open `index.html` in your favorite code editor
3. Customize the content!

That's it. You don't need to run `npm install` or start a dev server. Just double click the HTML file to view it in your browser.

## Customization Guide

### 1. Changing Your Information
Open `index.html` and search for "John Doe". Replace the name, bio, and contact email with your own.

### 2. Updating Skills
In the `<section id="skills">`, you can swap out the Font Awesome icons (`<i class="fab fa-html5"></i>`) and text to match your actual tech stack. 

Find icons at [Font Awesome](https://fontawesome.com/search?o=r&m=free).

### 3. Adding Projects
Navigate to the `<section id="projects">`. Each project is wrapped in a `<div class="project-card">`. Duplicate one of these blocks to add more projects. Replace the image URL in the inline style, and update the text and tags.

### 4. Changing Theme Colors
Open `style.css` and look at the `:root` variables at the very top.

```css
:root {
    --bg-color: #0a192f;      /* Background */
    --text-main: #ccd6f6;     /* Main headers */
    --text-muted: #8892b0;    /* Paragraphs */
    --accent: #64ffda;        /* Highlight color (the cyan/green) */
    --card-bg: #112240;       /* Project cards */
    --card-bg-hover: #233554;
}
```

Change `--accent` to your favorite brand color (e.g., `#ff4757` for a nice red, or `#3b82f6` for a crisp blue). The entire site will update automatically.

## Deployment

Because this is a static site with no build process, you can deploy it literally anywhere for free in under 60 seconds:

- **GitHub Pages:** Just enable Pages in your repo settings.
- **Vercel / Netlify:** Drag and drop the folder, or connect your GitHub repo.
- **CPanel/Shared Hosting:** Upload the files via FTP or File Manager.

## License

MIT License - feel free to use this for your own portfolio, modify it, and make it yours!
