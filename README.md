<div align="center">

# PincoPanco: styled-components to Tailwind

**A landing page for a social network app, migrated from styled-components to Tailwind CSS.**

<a href="https://migrate-stylecomponent-to-tailwind.vercel.app"><img src="https://img.shields.io/badge/Live_demo-migrate--stylecomponent--to--tailwind.vercel.app-000?style=for-the-badge&logo=vercel" alt="Live demo"></a>

<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"> <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">

</div>

<br>

<p align="center"><a href="https://migrate-stylecomponent-to-tailwind.vercel.app"><img src="docs/screenshot.jpg" alt="PincoPanco landing page with a phone mockup of the chat app" width="900"></a></p>

## About

The task was to take an existing React landing page styled with styled-components and rebuild its styling with Tailwind CSS, without changing how the page looks or behaves. Components were converted one by one into Tailwind utility classes, with shared colors and spacing moved into the Tailwind config.

## Features

- Landing page with hero, feature cards and app store links
- Privacy policy and contact pages with React Router
- Shared theme context available to every component
- Reusable button, card, pill, link and icon components
- Class names sorted automatically with the Prettier Tailwind plugin

## Run it locally

```bash
git clone https://github.com/Zalbo-GJ/Migrate-StyleComponent-to-Tailwind.git
cd Migrate-StyleComponent-to-Tailwind
npm install
npm start
```

## Tech stack

| Layer | Tools |
| --- | --- |
| UI | React 18, React Router, React Helmet |
| Styling | Tailwind CSS, PostCSS, classnames |
| Tooling | Create React App, Prettier |

---

<sub>Built by <a href="https://github.com/Zalbo-GJ">Zalbo</a>.</sub>
