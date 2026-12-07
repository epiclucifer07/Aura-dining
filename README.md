# Aura Dining

![HTML](https://img.shields.io/badge/HTML-5-E34F26?style=flat-square&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-CDN-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Web_SDK-FFCA28?style=flat-square&logo=firebase&logoColor=111827)

Aura Dining is a small restaurant website prototype with a sign-in screen and a dining dashboard. The public branch contains plain HTML pages with Tailwind CSS and Firebase's web SDK loaded in the browser.

## Current scope

- Sign-in UI and client-side Google and Microsoft authentication handlers.
- A restaurant dashboard page with dining content and interface states.
- CDN-loaded Tailwind CSS, Font Awesome, and Google Fonts.

The repository contains duplicate numbered copies of the index and dashboard pages. Use **index.html** as the entry page and **dashboard.html** as the main dashboard while the duplicates are reviewed.

## Run locally

Python 3 is enough to serve the static files:

    python -m http.server 8000

Open **http://localhost:8000** in a browser. The visual pages can be explored without a build step. Authentication and any Firebase-backed data require a matching Firebase project, enabled sign-in providers, and configuration in the page scripts.

## Technology

HTML · Tailwind CSS CDN · Firebase Web SDK · Font Awesome

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Please include the page, browser, and steps needed to reproduce a UI issue.

## License

No license file is present in this repository. Add a license before inviting reuse or redistribution.

