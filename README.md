# Student Management App

A React dashboard for mentors at Goal-Oriented Academy (GOA) to keep track of their students: roles, groups, learning speed, GitHub activity and contact links, all in one table.

**Live demo:** [goa-student-management.netlify.app](https://goa-student-management.netlify.app)

## Features

- Sign up and sign in; each mentor has their own account and student list
- Protected route: the dashboard opens only after sign in
- Students table with role, name, age, email, group, speed, GitHub and Facebook links
- Add a student, open their details and edit any field
- Delete a student with a confirmation dialog
- Search by a field chosen from a dropdown: name, role, email, age, group, speed and more
- Log out

## Tech stack

- React 18
- React Router
- Vite
- localStorage for mentors and their students
- Deployed on Netlify

## Getting started

```bash
git clone https://github.com/The1stRule/Student-Management-App.git
cd Student-Management-App
npm install
npm run dev
```

The app opens on `http://localhost:5173`.

## Project structure

```
src/
  App.jsx                    routes and current user state
  components/
    Register.jsx             sign up
    Authorization.jsx        sign in
    ProtectedRote.jsx        redirects guests to sign in
    Students.jsx             dashboard: table, search, add student, log out
    StudentInfo.jsx          student details
    EditStudentInfo.jsx      edit form
    ConfirmationBox.jsx      delete confirmation
```

## Notes

Authentication is a client-side simulation for learning purposes: accounts and passwords are stored in the browser's localStorage, so it is not secure. A real version would need a backend with a database, hashed passwords and token-based auth.
