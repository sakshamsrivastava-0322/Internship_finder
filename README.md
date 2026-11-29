# InternPath – Internship Finder

A responsive, single-page web app that helps students find internships and see how well their skills match each role. Add your skills, search and filter listings, save the ones you like, and track every application from first save to offer.

**Live demo:** `https://sakshamsrivastava-0322.github.io/<repo-name>/`

> Replace `<repo-name>` with this repository's name after enabling GitHub Pages.

## Features

- **Smart search:** find roles by title, company, domain or required skill.
- **Powerful filters:** location, work mode (Remote, Hybrid, Onsite), domain, duration and minimum monthly stipend.
- **Skill matching:** add your skills and get a match percentage for every internship, with matched skills in green.
- **Skill gap insights:** each role lists the skills you still need before applying.
- **Sorting:** best match, highest stipend, newest, or soonest deadline.
- **Save internships:** bookmark roles and review them in a dedicated Saved tab.
- **Application tracker:** a Kanban-style board with Saved, Applied, Interview and Offer stages, plus summary counts.
- **Detail view:** role description, deadline countdown and quick actions.
- **Modern UI:** gradient hero, animated cards, light and dark themes, and a fully responsive layout.
- **Persistent data:** your skills and saved items are stored in the browser with `localStorage`.

## Tech Stack

- HTML5, CSS3 (custom properties, Grid, Flexbox)
- Vanilla JavaScript (no frameworks or build step)
- Zero dependencies: a single `index.html` file

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/sakshamsrivastava-0322/<repo-name>.git
   ```
2. Open `index.html` in any modern browser.

## Deploy with GitHub Pages

1. Go to **Settings → Pages**.
2. Set Source to **Deploy from a branch**, then choose `main` and `/ (root)`.
3. Save, and your site will be live in a minute or two.

## Project Structure

```
.
├── index.html   # App markup, styles and logic
└── README.md
```

## Notes

The internship listings in this demo are sample data. To show live postings, replace the `D` array in `index.html` with data fetched from a job-board API.

## Roadmap

- Live listings from a job-board API
- Resume, GitHub and LinkedIn parsing for automatic skill detection
- AI-powered recommendations and skill-gap learning paths
- User accounts and email reminders for deadlines

## Author

**Saksham Srivastava**
GitHub: [@sakshamsrivastava-0322](https://github.com/sakshamsrivastava-0322)
