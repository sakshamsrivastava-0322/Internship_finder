# InternPath – Requirements

## 1. Purpose
A web app that helps students discover internships, compare them with their own skills, and track applications.

## 2. Users
- College students and fresh graduates looking for internships.

## 3. Functional Requirements
| ID | Requirement |
|----|-------------|
| FR-1 | Display a list of internships with title, company, location, work mode, duration, stipend and required skills. |
| FR-2 | Search by role, company, domain or skill. |
| FR-3 | Filter by location, work mode (Remote, Hybrid, Onsite), domain, duration and minimum stipend. |
| FR-4 | Sort by best skill match, highest stipend, newest and soonest deadline. |
| FR-5 | Let the user add and remove their own skills. |
| FR-6 | Show a skill-match percentage for every internship. |
| FR-7 | Highlight matched skills and list the missing skills (skill gap). |
| FR-8 | Show a detail view with description, deadline countdown and actions. |
| FR-9 | Let the user save and unsave internships. |
| FR-10 | Provide an application tracker with Saved, Applied, Interview and Offer stages and summary counts. |
| FR-11 | Provide a Reset filters action and an empty-state message when nothing matches. |
| FR-12 | Persist skills and saved items in the browser between visits. |

## 4. Non-Functional Requirements
| ID | Requirement |
|----|-------------|
| NFR-1 | Professional, modern visual design with light and dark themes. |
| NFR-2 | Responsive layout for phones, tablets and desktops. |
| NFR-3 | Single-file app with no build step and no external dependencies. |
| NFR-4 | Fast: all filtering and sorting happens instantly in the browser. |
| NFR-5 | Accessible basics: labelled inputs, buttons with aria-labels, keyboard Escape closes dialogs. |
| NFR-6 | Deployable on any static host (GitHub Pages, Vercel, Netlify). |

## 5. Out of Scope (current version)
- Live job-board data (listings are sample data).
- User accounts and server-side storage.
- Resume, GitHub and LinkedIn parsing.

## 6. Future Enhancements
- Connect a job-board API for live postings.
- Resume parsing for automatic skill detection.
- AI recommendations and learning paths for missing skills.
- Deadline reminders by email.
