# Kabeerul Ali — Full-Stack Developer Portfolio

> A live, full-stack personal portfolio built to present my profile, technical skills, projects, and professional work.

🌐 **Live Portfolio:** https://exploreuniversebykabeer.netlify.app/  
💻 **Portfolio Source Code:** https://github.com/kabeerul-ali/kabeerul-ali  
👤 **Developer:** [Kabeerul Ali](https://github.com/kabeerul-ali)

---

## Overview

This repository is the public showcase page for my personal developer portfolio. The portfolio is designed to give recruiters, collaborators, and visitors a clear view of my development skills, selected projects, and professional background.

The live portfolio is a dynamic full-stack application rather than a static landing page. Its content is connected to a backend and can be maintained through a protected administration area.

**This repository is for presentation and documentation.** The application source code is maintained separately in the portfolio source-code repository linked above.

## Portfolio Highlights

- **Personal profile:** Introduces my developer profile, designation, tagline, and social links.
- **About section:** Shares my background and developer journey.
- **Projects showcase:** Presents project details, technology stacks, categories, and project links.
- **Skills section:** Organizes technical skills by category and proficiency.
- **Contact form:** Allows visitors to send an inquiry through the portfolio.
- **Admin dashboard:** Provides authenticated content management for profile information, projects, skills, and received messages.
- **Responsive interface:** Built to support desktop and mobile screens.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Frontend | React 19, Vite, React Router |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Token (JWT), bcryptjs |
| API | REST API |
| Security | Helmet, CORS, express-rate-limit |
| Languages | JavaScript, HTML, CSS |

## Application Structure

The application is organized into separate frontend and backend areas:

- **Frontend:** React application, public pages, routing, API integration, authentication context, and admin dashboard.
- **Backend:** Express server, database connection, models, controllers, and API routes.
- **Database:** MongoDB collections for profile, projects, skills, contact messages, and admin accounts.

## Admin Capabilities

The protected admin area supports:

- Dashboard overview and content counts.
- Profile information management.
- Project creation, editing, and deletion.
- Skill management with categories and proficiency levels.
- Viewing and managing contact messages.

Administrative routes are protected with JWT-based authentication. Public contact submissions are validated and rate-limited on the server.

## Featured Sections

Explore the live website to view the latest portfolio content:

1. Home
2. About
3. Projects
4. Skills
5. Contact

## Repository Contents

```text
My-Portfolio-Showcase/
├── README.md
└── media/
    └── .gitkeep
```

The `media/` directory is reserved for portfolio presentation assets such as screenshots, banners, and other supporting visuals.

## Links

- **Live Website:** https://exploreuniversebykabeer.netlify.app/
- **Source Code:** https://github.com/kabeerul-ali/kabeerul-ali
- **GitHub Profile:** https://github.com/kabeerul-ali

## About Me

I am a Full-Stack MERN Developer interested in building responsive web experiences, REST APIs, database-driven applications, and practical tools that solve real problems. I work with JavaScript across the frontend and backend and continue to strengthen my skills through hands-on projects.

---

*Thanks for visiting my portfolio showcase. Feel free to explore the live website and connect through my GitHub profile.*
