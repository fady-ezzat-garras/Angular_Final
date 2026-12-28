# Online Exam System — Angular Frontend

A standalone Angular frontend for an online examination platform. Students register or sign in, browse available exams, complete timed attempts, and review results. Administrators land on a role-protected dashboard. Authentication uses JWT tokens, route guards, and an HTTP interceptor.

This repository contains **only the frontend**. The backend API is a separate service and must be running for login, exam, and result features to work.

## Features

### Authentication
- Login and registration with reactive forms and client-side validation
- Role selection at registration (`student` or `admin`)
- Session persistence in `localStorage` (token and user profile)
- Logout through the API, with local session cleanup if the request fails
- Guest-only access to auth pages; signed-in users are redirected by role

### Student experience
- Dashboard with available exams, completed attempts, average score, and pending results
- Exam details page with duration, question count, total points, question preview, and instructions
- Timed exam taking for multiple-choice, true/false, and essay questions
- Countdown timer with a warning near the end of the attempt and automatic submit when time expires
- Answer auto-save while navigating questions, plus a confirmation step before final submit
- Result view with score (or pending status), duration, answer rate, and performance feedback
- Results history with filters for all, completed, and pending attempts
- Retake option when a completed score is below 70
- Student sidebar for dashboard, results, and logout

### Admin experience
- Role-protected admin dashboard with a welcome header and logout
- Overview cards for exam, question, results, and user management

### Security and routing
- Functional route guards:
  - `guestGuard` — login and register
  - `studentGuard` — student dashboard, exam flow, and results
  - `adminGuard` — admin dashboard
  - `authGuard` — generic authenticated-access helper
- JWT interceptor that attaches `Authorization: Bearer <token>` and JSON headers
- Automatic logout on HTTP 401 responses
- Lazy-loaded standalone route components

## Tech stack

Versions below are the ranges declared in `package.json`.

| Technology | Version |
| --- | --- |
| Angular | `^19.2.0` |
| Angular CLI / build tooling | `^19.2.12` |
| TypeScript | `~5.7.2` |
| RxJS | `~7.8.0` |
| Zone.js | `~0.15.0` |
| Karma / Jasmine | unit testing |

The app uses Angular standalone components, signals for local UI state, the Angular Router, `HttpClient`, and reactive forms.

## Getting started

### Prerequisites
- [Node.js](https://nodejs.org/) (LTS recommended; Angular 19 supports Node 18.19+, 20.11+, and 22+)
- npm
- A running instance of the separate backend API

### Install

```bash
git clone https://github.com/fady-ezzat-garras/Angular_Final.git
cd Angular_Final
npm install
```

### Configure the API URL

There is no `environment.ts` file in this project. The API base URL is currently hardcoded in:

- `src/app/core/services/auth.service.ts`
- `src/app/core/services/exam.service.ts`

Update the `API_BASE_URL` constant in **both** files so it points at your backend, for example:

```ts
private readonly API_BASE_URL = 'http://localhost:8000/api';
```

The frontend expects a REST API under that base path, including endpoints such as `/login`, `/register`, `/logout`, `/me`, `/exams`, `/attempts`, and `/results`.

Because the API host is configured in application code, the backend must allow requests from the Angular dev server origin (typically `http://localhost:4200`).

### Run the development server

```bash
ng serve
```

or:

```bash
npm start
```

Open [http://localhost:4200/](http://localhost:4200/). The app reloads when source files change.

### Build

```bash
ng build
```

Production artifacts are written to `dist/angular-final`.

### Tests

```bash
ng test
```

## Project structure

```text
src/
├── app/
│   ├── core/
│   │   ├── guards/            # Route guards (auth, student, admin, guest)
│   │   ├── interceptors/      # JWT / HTTP interceptor
│   │   ├── models/            # Auth and exam TypeScript interfaces
│   │   └── services/          # AuthService and ExamService
│   ├── features/
│   │   ├── admin/dashboard/   # Admin dashboard
│   │   ├── auth/              # Login and registration
│   │   └── student/           # Dashboard, exam flow, results, sidebar
│   ├── app.component.ts       # Root layout
│   ├── app.config.ts          # Router and HTTP providers
│   └── app.routes.ts          # Application routes
├── index.html
├── main.ts
└── styles.css
```

## Application routes

| Path | Access | Description |
| --- | --- | --- |
| `/auth/login` | Guest | Sign in |
| `/auth/register` | Guest | Create an account |
| `/dashboard` | Student | Student home and available exams |
| `/exam/:id/details` | Student | Exam overview and start action |
| `/exam/:examId/attempt/:attemptId` | Student | Timed exam attempt |
| `/exam/result/:attemptId` | Student | Single attempt result |
| `/results` | Student | Results history |
| `/admin` | Admin | Admin dashboard |

Unauthenticated visits to protected routes redirect to login. Authenticated users who open the wrong role area are sent to their own home route.

## Author

**Fady Ezzat**

- GitHub: [https://github.com/fady-ezzat-garras](https://github.com/fady-ezzat-garras)
- LinkedIn: [https://www.linkedin.com/in/fady-ezzat-garras/](https://www.linkedin.com/in/fady-ezzat-garras/)
