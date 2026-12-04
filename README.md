# Portfolio — Milestone 1

This is a dependency-free personal portfolio homepage. It uses only HTML, CSS, and JavaScript, so it is easy to open, understand, and edit in VS Code.

## Run it locally

1. Open this folder in VS Code:

   ```powershell
   code .
   ```

2. Open `index.html` in your browser.

3. For automatic browser refresh while you edit, install the **Live Server** extension in VS Code, then right-click `index.html` and choose **Open with Live Server**.

There is no `npm install`, build command, or framework required.

## Project structure

```text
start-building-my-portfolio-milestone-1/
├── index.html          # Page content and accessible structure
├── css/
│   └── style.css       # Layout, colours, responsive design, animation
├── js/
│   └── script.js       # Mobile menu, reveal effects, active navigation, year
├── assets/
│   └── images/         # Put your future project screenshots and portrait here
├── work/               # Scratch files; not part of the website
├── outputs/            # Finished deliverables when you create them
└── README.md           # This guide
```

## What is already working

- Responsive header and mobile menu, including Escape-to-close and keyboard support
- Hero, about, skills, work, and contact sections
- Scroll navigation with the current section highlighted
- Project cards that link to the projects listed in the supplied reference
- CSS-only artwork, so the first version does not need image files
- Subtle reveal effects that respect the visitor’s reduced-motion preference
- Automatic footer year

## First edits to make

Open `index.html` and update these areas first:

1. The hero introduction under `Building digital ideas with care.`
2. The three quick facts (`CGPA`, project count, and location).
3. Each project’s title, description, link, and technology tags.
4. Email, LinkedIn, and GitHub links in the contact section.
5. When you have screenshots, add them in `assets/images/` and replace the CSS-only project visuals.

The visual system lives at the very top of `css/style.css` in the `:root` block. Change `--accent`, `--bg`, and `--text` to quickly try a different look.

## A realistic 2–3 hour daily plan

| Day | Focus | Outcome |
| --- | --- | --- |
| 1 | Personalize the copy and links | Homepage feels like yours |
| 2 | Collect or make three project screenshots | Work cards have real visuals |
| 3 | Check phone, tablet, and desktop layouts | Responsive polish |
| 4 | Add an education or resume section | More complete story |
| 5 | Proofread, test links, and deploy | Shareable first portfolio |

## Before publishing

- Check the site at a narrow mobile width and a wide desktop width.
- Tab through the page: every link and button should show a visible focus ring.
- Confirm each external link opens the right destination.
- Replace any personal details that are no longer accurate.

