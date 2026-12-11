# Mashhood Portfolio

The author's personal portfolio website: a small static site that
introduces him, lists his skills and projects, and gives visitors
a way to contact him.
Author: Mashhood Ali

This is a personal portfolio site, not a product and not a demo.
Six plain HTML pages share one stylesheet and one navigation bar.
There is no build step, no framework, and no JavaScript file: open
a page in a browser and it works.

## Screenshots

Real rendered screenshots, captured 11 Dec 2026 in headless
Chromium. The site was served locally with
`python3 -m http.server` and each page was opened in the browser
at the size shown.

![Home page, desktop 1280px](screenshots/Mashhood-Portfolio/homepage-desktop-1280.png)
*Home page at 1280px: navigation bar, greeting, and tagline.*

![Home page, phone 390px](screenshots/Mashhood-Portfolio/homepage-mobile-390.png)
*Home page at 390px phone width. The navigation wraps to two lines
and the greeting stays legible.*

![Projects page, desktop 1280px](screenshots/Mashhood-Portfolio/projects-desktop-1280.png)
*Projects page at 1280px: the three project cards, Snake Game
(C++), MAS Elite Drive Website, and Personal Portfolio.*

![Contact page, desktop 1280px](screenshots/Mashhood-Portfolio/contact-desktop-1280.png)
*Contact page at 1280px: contact details and the message form.
The form is taller than the viewport, so the Send button sits
just below the fold in this shot.*

## What is real, and what is not

Real: the site is six working pages with a shared top navigation
bar and a footer on every page. The projects page lists three real
projects with short descriptions. The skills page lists six
skills. The contact page shows the author's email, GitHub, and
LinkedIn, and has a working message form.

Not real, or not the whole story: this is an early portfolio, and
it reads like one. The home page is a greeting and a tagline, not
a showcase of work. The projects page has three short cards and no
links to the projects themselves, no screenshots, and no code.
The contact form works, but it sends through Web3Forms, a
third-party form service, and its access key sits in plain text in
`contact.html`, so anyone who reads the repo can see it and submit
through it. The form redirects to a Thank You page hosted on the
live site. Nothing on the site is interactive beyond navigation
and the form; there is no JavaScript.

## Pages

| Page | What is on it |
|---|---|
| `index.html` | Home: greeting, tagline, navigation |
| `about.html` | About: short introduction and registration number |
| `skills.html` | Skills: HTML, CSS, C++, Python Basics, AI Tools, GitHub |
| `projects.html` | Projects: three project cards (see below) |
| `contact.html` | Contact details and a message form |
| `thanks.html` | Thank You page shown after the form is sent |

## Projects listed on the site

| Project | What the site says about it |
|---|---|
| Snake Game (C++) | A simple snake game built using C++ and Dev-C++ IDE |
| MAS Elite Drive Website | A luxury automotive brand website built using HTML and CSS with a single-page design |
| Personal Portfolio | This portfolio website, created using HTML and CSS |

The site lists these three projects by name and one-line
description only. It does not link to any of them, and it does not
show what they look like.

## How it works

There is nothing to build. Each page is a plain HTML file that
links the same `style.css`. The top navigation bar is copied into
every page with the current page marked active, and a footer bar
with the author's name and the year sits at the bottom of every
page. The contact form is a plain HTML form that posts to
`https://api.web3forms.com/submit` with the visitor's name, email,
and message, then redirects to the Thank You page. That is the
only part of the site that talks to anything outside the browser.

## Build and run

There is no build step.

```bash
cd Mashhood-Portfolio
python3 -m http.server 8000
```

Open http://127.0.0.1:8000/index.html in a browser. Or just open
`index.html` directly from the folder; the pages and the
stylesheet are all local files, so they work without a server.
The form on the contact page needs an internet connection to reach
Web3Forms; everything else works offline.

## Requirements

- Any modern browser. Nothing to install.

## Honest limitations

- Three projects, described in one line each, with no links,
  screenshots, or code.
- No JavaScript and no interactivity beyond navigation and the
  contact form.
- The contact form depends on Web3Forms, and its access key is
  visible in `contact.html` to anyone who reads the repo.
- The Thank You redirect points at the live hosted site, so it
  only lands correctly when the site is deployed at that address.

## Verification status (11 Dec 2026, plain words)

Verified by serving the repo locally with `python3 -m http.server`
and opening it in headless Chromium: the Home page (1280px and
390px), the Projects page, and the Contact page all render as
shown in the screenshots above. All six pages exist in the repo.

Not verified: the About, Skills, and Thank You pages were not
screenshotted, and the contact form was not submitted, so the
Web3Forms send and the Thank You redirect are unproven here.
