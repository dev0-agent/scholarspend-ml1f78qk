# Task List

This file shows the current progress of all tasks in this project.
It is automatically updated by dev0 as tasks are completed.

---

## Phase 1

- [ ] ⏳ **Project Initialization & Configuration**
  Initialize a new TanStack Start project. Configure Tailwind CSS for styling. Set up Biome or ESLint for code quality. Create the basic folder structure for routes and components.

- [ ] ⏳ **Database Setup & Schema Definition**
  Set up SQLite and Drizzle ORM. Define the database schema with two main tables: 'categories' (id, name, color, budget_limit) and 'expenses' (id, amount, description, date, category_id). Create the database connection utility.

- [ ] ⏳ **Seed Script & Core Utilities**
  Create a seed script to populate the database with default student categories (Food, Transport, Books, etc.). Create shared utility functions for currency formatting and date manipulation.

## Phase 2

- [ ] ⏳ **Backend: Server Functions for Expenses**
  Implement TanStack Start Server Functions for the Expense entity: `getExpenses` (with sorting/filtering), `createExpense`, `deleteExpense`, and `updateExpense`. Ensure Zod validation is applied to inputs.

- [ ] ⏳ **Frontend: App Layout & Navigation**
  Create the main application layout component (`_layout.tsx`). Implement a responsive sidebar (desktop) and bottom navigation bar (mobile) linking to Dashboard, Expenses, and Settings.

- [ ] ⏳ **Frontend: Expense List View**
  Build the Expenses route. Fetch data using the `getExpenses` server function. Render a list of expenses grouped by date. Implement a delete button for each item.

- [ ] ⏳ **Frontend: Add Expense Form**
  Create a modal or page for adding expenses. Use React Hook Form with Zod resolver. Connect the form submission to the `createExpense` server function. Include a category selector.

## Phase 3

- [ ] ⏳ **Backend & Frontend: Category Management**
  Implement server functions for Category CRUD. Create a Settings page where users can add new categories or edit existing budget limits.

- [ ] ⏳ **Dashboard: Budget Overview Cards**
  Create the Dashboard home page. Calculate total spending vs. total budget for the current month. Display summary cards (e.g., 'Spent this month', 'Remaining Budget').

- [ ] ⏳ **Dashboard: Visual Analytics**
  Integrate a charting library (e.g., Recharts). Add a Pie Chart to the dashboard showing spending distribution by category for the current month.

## Phase 4

- [ ] ⏳ **Polish: Loading States & Error Handling**
  Implement Skeleton loaders for data fetching states. Add global error boundaries for server function failures. Add toast notifications for success/error actions.

- [ ] ⏳ **Polish: Dark Mode & Styling Refinements**
  Implement a dark mode toggle using Tailwind's dark mode class strategy. Refine mobile spacing and touch targets.

---

_Last updated by dev0 automation_
