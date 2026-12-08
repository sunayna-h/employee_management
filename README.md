# Employee Management System

A MERN web application for managing people, work and resources inside a company: employee records and attendance, leave, tasks and objectives, performance review, meetings and room booking, projects, budget and feedback.

Live demo: https://employeemanagementspsa.vercel.app

Built as a university team project. The repository holds the whole system; the sections below say which parts I worked on.

## My contribution

**Tasks and objectives module**

- Task creation, assignment, status tracking and task detail views, with objectives grouped above the tasks that serve them.
- Document import: a manager uploads a brief or a requirements document and the module drafts a task list from it using the Google Gemini API, which the manager then edits and confirms before anything is saved.
- Overdue handling, so tasks past their due date are surfaced rather than lost in a list.

**Performance review features**

- A record-versus-reviewers view that sets an employee's own logged work against the ratings their reviewers gave, so a gap between the two is visible instead of hidden inside a single score.
- A rebalance tool that compares reviewers against each other, using percentile ranks and rank correlation so that a strict reviewer and a lenient one can be read on the same scale.

**Budget**

- Expenses recorded against a budget line fold into the amount already spent rather than into the forecast, so the remaining budget stays honest as the year runs.

## Stack

React (Vite), Node.js, Express, MongoDB, Bootstrap. Deployed on Vercel.

## Running it locally

```bash
# backend
cd backend
npm install
npm start

# frontend, in a second terminal
cd frontend
npm install
npm run dev
```

The backend reads its MongoDB connection string and its Gemini API key from environment variables; it does not ship with credentials.
