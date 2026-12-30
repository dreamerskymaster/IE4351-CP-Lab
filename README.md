# IE4351-CP-Lab

Interactive slide-based lab materials for the IE 4531 Cyber-Physical Manufacturing course, for students, lab leads, and instructors.

<!-- demo GIF: add docs/demo.gif here -->

```bash
python3 -m http.server 8000
```

## What it does

- Provides a central hub (`index.html`) that links every lab session, the MIE Lab Safety Guide, and the VLAB install guide.
- Covers six slide decks: Lab 1 on the Festo CP Factory, Lab 2 on CNC milling, Lab 3A on FDM 3D printing, Lab 3B on laser engraving, Lab 4 on online robot programming with the UR5e, and Lab 5 on offline robot programming with OCTOPUZ.
- Includes mandatory safety orientation material and step-by-step VLAB / OCTOPUZ setup instructions.
- Navigates slides with keyboard arrow keys or on-screen buttons, with progress bars, embedded countdown timers, and a responsive dark and light theme.
- Runs fully offline from plain HTML, CSS, and JavaScript. No build step, server, or internet connection is needed.
- Ships eight AI-generated equipment images in the repository root for visual context.

## How it works

- Pure HTML, CSS, and vanilla JavaScript. Each lab is one self-contained HTML file: `index.html`, `lab1.html`, `lab2.html`, `lab3a.html`, `lab3b.html`, `lab4.html`, `offline_robot_programming_lab.html`, `mie_lab_safety_guide.html`, and `vlab-install-guidance.html`.
- Equipment images are `img_*.png` files in the same folder as the HTML files. They must stay together for the pages to display correctly.
- Slides use arrow key and button navigation with CSS transitions. Hero slides use the `.hero-image-wrapper` and `.hero-image-overlay` classes.
- Supporting files include `Subtractive Manufacturing Lab Tutorial.pdf`, `Lab 2.jpg`, `docs/demo.gif`, and the launch video in `brag-output/`.
- `.github/workflows/static.yml` deploys the static content to GitHub Pages on pushes to `main`.

## Run it locally

Open `index.html` in any modern browser. You can also start a local server:

```bash
cd IE4351-CP-Lab
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser.

## Project context

Northeastern University, MIE Department. Course materials created and maintained by Ajith Srikanth. The repo name and earlier README say IE 4351; the slide decks label the course IE 4531.

## License

No license file yet.

Built by [Ajith Srikanth](https://manufx.vercel.app) · [GitHub](https://github.com/dreamerskymaster)
