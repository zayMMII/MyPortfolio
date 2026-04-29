# Zein eldine Kaddour - Engineering Portfolio

A modern, responsive, and professional one-page portfolio website designed for Zein eldine Kaddour, an Industrial Engineering student.

## Features
- **Dark Modern Technical Design**: Built with a sleek dark theme, utilizing slate grays, and accented with a blue-to-purple gradient to establish a premium engineering aesthetic.
- **Responsive Layout**: Fully adaptive for mobile, tablet, and desktop viewing. Includes a hamburger menu for mobile devices.
- **Smooth Scrolling & Animations**: Implemented lightweight Intersection Observer animations for smooth reveals as users scroll down the page.
- **Semantic Structure**: Written in pure HTML5, CSS3, and Vanilla JavaScript without the overhead of heavy frameworks like React.

## File Structure
- `index.html`: The main structural file containing all the website's content and semantic sections.
- `style.css`: Contains the design system, CSS variables, dark theme colors, flexbox/grid layouts, and media queries.
- `script.js`: Handles interactive elements such as mobile navigation toggling and scroll-based fade-in animations.
- `README.md`: Project documentation.

## How to Run Locally
1. Clone or download this repository.
2. Open the directory containing the files.
3. Simply double-click on `index.html` to open it in your default web browser. Alternatively, use a tool like VS Code Live Server for hot-reloading during development.

## Customization Instructions

### Updating Images & Files
The website looks for images and your CV inside the `assets/` folder.
To use your actual files, simply replace the mock files in the `assets/` folder with your real files. Ensure that the new files have the exact same filenames as the ones currently there (e.g., `profile-photo.jpg`, `okt-ant-aircraft.jpg`), or update the `src="..."` paths in `index.html` to match your new filenames.

To update your CV, replace `assets/Zein-Kaddour-CV.pdf` with your actual CV document, or change the link in the Contact Section.

### Updating Links
In the Contact section at the bottom of `index.html`, replace `#` in the LinkedIn and GitHub anchor tags with your actual profile URLs.

### Design Updates
All colors and fonts are controlled via CSS Variables at the top of `style.css` in the `:root` pseudo-class. Modifying these variables will safely update the theme across the entire site.

## Privacy Notice
As requested, personal contact numbers and physical addresses are omitted. Communication is directed through email and professional networking links (LinkedIn).
