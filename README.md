# Damilola's Portfolio

[![React](https://img.shields.io/badge/React-18.3.1-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![React Router](https://img.shields.io/badge/React_Router-6.26.2-CA4245?logo=reactrouter&logoColor=white)](https://reactrouter.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Create React App](https://img.shields.io/badge/Create_React_App-5.0.1-09D3AC?logo=createreactapp&logoColor=white)](https://create-react-app.dev/)
[![Firebase Hosting](https://img.shields.io/badge/Firebase_Hosting-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/docs/hosting)

A personal portfolio website for **Oluwadamilola Elizabeth Adeniji**, showcasing her background, selected product and UI/UX design projects, and contact information. Visitors can explore project case studies, learn about her experience and get in touch.

## Key Features

- **Portfolio homepage** introducing the designer and featuring selected case studies.
- **Project gallery** with individual case-study pages containing project context, scope, design details and outcomes.
- **About page** presenting biography, education and professional experience.
- **Contact page** with links to email, WhatsApp, LinkedIn and telephone contact.
- **Responsive navigation** for moving between the main portfolio sections.
- **Animated page elements** using AOS (Animate On Scroll).
- **Dynamic page metadata** for portfolio sections and individual project case studies.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| React 18 | User interface development |
| Create React App | Development tooling and production builds |
| React Router 6 | Client-side routing and navigation |
| CSS | Global and component-level styling |
| AOS | Scroll-triggered animations |
| React Icons | Interface icons |
| React Responsive Carousel | Carousel interactions |
| React Helmet Async | Page-level document metadata |
| DOMPurify | Sanitising HTML rendered in project case-study content |
| Firebase Hosting | Static site hosting and deployment |

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

Clone the repository:

```bash
git clone https://github.com/olamadeN/dami-portfolio.git
```

Move into the project directory:

```bash
cd dami-portfolio
```

Install dependencies:

```bash
npm install
```

### Run Locally

Start the development server:

```bash
npm start
```

The application will be available at [http://localhost:3000](http://localhost:3000).

### Create a Production Build

```bash
npm run build
```

The optimised static build is generated in the `build/` directory.

## Project Structure

```text
dami-portfolio/
├── public/
│   ├── data/
│   │   └── caseStudies.json
│   ├── images and documents
│   ├── index.html
│   ├── manifest.json
│   └── robots.txt
├── src/
│   ├── components/
│   │   ├── cards/
│   │   ├── carousel/
│   │   ├── footer/
│   │   ├── footerNav/
│   │   ├── loading/
│   │   └── nav/
│   ├── img/
│   ├── pages/
│   │   ├── about/
│   │   ├── contact/
│   │   ├── details/
│   │   ├── homepage/
│   │   └── work/
│   ├── App.js
│   ├── index.js
│   └── index.css
├── firebase.json
├── package.json
└── README.md
```

## Deployment

The repository includes Firebase Hosting configuration. To deploy, install and configure the [Firebase CLI](https://firebase.google.com/docs/cli), authenticate with the Firebase account that has access to the hosting project, then run:

```bash
npm run build
firebase deploy
```

The Firebase Hosting configuration publishes the contents of the `build/` directory and rewrites application routes to `index.html` for client-side routing.

## My Contributions

- Developed the portfolio frontend using React, structuring the application into reusable components and page-level modules.
- Implemented client-side navigation and dynamic project case-study routes using React Router.
- Built the project showcase experience, loading case-study content from a JSON data file.
- Integrated carousel and scroll-animation libraries to support project presentation and page interactions.
- Implemented page-specific metadata and sanitisation of HTML content used in case studies.
- Configured the project for static production builds and Firebase Hosting deployment.

---

Project repository: [github.com/olamadeN/dami-portfolio](https://github.com/olamadeN/dami-portfolio)
