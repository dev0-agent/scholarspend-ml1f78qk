# ScholarSpend 🎓

> Smart, student-centric finance tracking powered by TanStack Start.

ScholarSpend is a full-stack expense manager designed to help students track their finances with minimal friction. Built for speed and simplicity, it helps you keep an eye on your budget without getting bogged down in complex accounting software.

## 🛠 Tech Stack

- **Framework:** [TanStack Start](https://tanstack.com/start/latest) (React Router v7)
- **Language:** TypeScript
- **Database:** SQLite
- **ORM:** Drizzle ORM
- **Styling:** Tailwind CSS
- **Validation:** Zod
- **Charts:** Recharts

## ✨ Features

- **⚡️ Quick-Add:** Log expenses in seconds, optimized for mobile.
- **📊 Visual Dashboard:** See exactly where your money goes with intuitive charts.
- **🏷 Custom Categories:** Track what matters to you (Textbooks, Coffee, Rent).
- **💰 Budget Limits:** Set monthly caps and get visual warnings.
- **🌙 Dark Mode:** Easy on the eyes for late-night budgeting.

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/scholarspend.git
   cd scholarspend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Setup Database**
   ```bash
   # Push schema to SQLite file
   npm run db:push
   
   # (Optional) Seed with default data
   npm run db:seed
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

## 📂 Documentation

- [TASKLIST.md](./TASKLIST.md) - Tracking project progress.
- [LEARNINGS.md](./LEARNINGS.md) - Dev notes and architectural decisions.
- [.dev0/RULES.md](./.dev0/RULES.md) - AI coding agent rules.

## 📄 License

MIT