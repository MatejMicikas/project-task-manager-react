# Project & Task Manager - React App

A React application focused on **state management**, **component
composition**, and **dynamic UI rendering**.

The project serves as a portfolio piece demonstrating how to manage
multiple related pieces of state (projects and tasks), conditional
rendering, reusable components, and clean separation between UI and
logic.

------------------------------------------------------------------------

## Live Preview

https://project-task-manager-react.vercel.app/

------------------------------------------------------------------------

## Features

-   Create new projects
-   Select and view project details
-   Add tasks to a selected project
-   Delete tasks
-   Delete entire projects
-   Conditional UI rendering (no project selected / project selected
    view)
-   Reusable button, modal, and input components
-   Sidebar navigation between projects

------------------------------------------------------------------------

## Tech Stack

-   **React** (functional components, hooks)
-   **Vite**
-   **JavaScript (ES6+)**
-   **CSS**
-   **Tailwind CSS**

------------------------------------------------------------------------

## Project Structure

``` text
src/
├── components/
│   ├── ProjectsSidebar.jsx
│   ├── NewProject.jsx
│   ├── SelectedProject.jsx
│   ├── Tasks.jsx
│   ├── NewTask.jsx
│   ├── NoProjectSelected.jsx
│   ├── Modal.jsx
│   ├── Button.jsx
│   └── Input.jsx
├── assets/
│   └── no-projects.png
├── App.jsx
├── main.jsx
└── index.css
```

**Highlights:**

-   Centralized state management in `App.jsx`
-   Conditional rendering based on selected project
-   Reusable UI components (Button, Input, Modal)
-   Dynamic list rendering for projects and tasks
-   Clear separation of layout (Sidebar) and content views

------------------------------------------------------------------------

## Key Concepts Demonstrated

-   React component composition
-   Lifting state up
-   Managing related state (projects + tasks)
-   Immutable state updates
-   Conditional rendering
-   Dynamic list rendering with unique keys
-   Reusable component design
-   Controlled form inputs

------------------------------------------------------------------------

## How It Works

The application manages two core entities:

-   **Projects**
-   **Tasks (linked to a specific project)**

Users can:

1.  Create a new project
2.  Select a project from the sidebar
3.  Add tasks to the selected project
4.  Delete tasks
5.  Delete the entire project

The UI automatically updates based on the currently selected project
using React state-driven rendering.

If no project is selected, a placeholder screen is displayed.

------------------------------------------------------------------------

## Getting Started

### 1. Clone the repository

``` bash
git clone https://github.com/MatejMicikas/project-task-manager-react
cd project-task-manager-react
```

### 2. Install dependencies

``` bash
npm install
```

### 3. Run the development server

``` bash
npm run dev
```

The app will be available at:

    http://localhost:5173

------------------------------------------------------------------------

## Possible Improvements

-   Persist projects and tasks in localStorage
-   Add editing functionality for projects and tasks
-   Add drag & drop task ordering
-   Add due dates for tasks
-   Add unit tests
-   Convert to TypeScript
-   Add authentication and backend integration

------------------------------------------------------------------------

## 👤 Author

Matej Micikáš\
Front-end / JavaScript developer\
Interested in clean React architecture and maintainable code

------------------------------------------------------------------------

## License

This project is open source and available under the [MIT](LICENSE)
License.