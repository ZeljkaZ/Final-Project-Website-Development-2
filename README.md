# ACME Financial Dashboard

## Project Information

This application was developed as the final project for the **Web Development 2** course at **Laurea University of Applied Sciences (Laurea UAS)**, course code **TO00CD51-3001**.

The assignment was to build a full-stack financial dashboard application called **ACME Financial Dashboard**, following the official Next.js tutorial:

[Next.js Learn – Dashboard App](https://nextjs.org/learn/dashboard-app)

The tutorial provided the starting point and guided the development of the application. The project was implemented by following the tutorial chapters and exercises.

## Application Preview

![ACME Financial Dashboard](public/acme_dashboard.png)

## Live Application and Source Code

- **Deployed application:** https://fullstack-project-acme-dashboard.vercel.app/dashboard
- **GitHub repository:** https://github.com/ZeljkaZ/Final-Project-Website-Development-2

## Technologies Used

- **Next.js** – React framework and application routing.
- **React** – User interface components.
- **TypeScript** – Type-safe application development.
- **Tailwind CSS** – Styling and responsive design.
- **PostgreSQL** – Relational database.
- **Neon** – Hosted PostgreSQL database.
- **NextAuth.js** – User authentication.
- **Zod** – Form validation.
- **Vercel** – Application deployment and hosting.

## Main Features

- User login and logout functionality.
- Dashboard overview with revenue charts and financial summary cards.
- Invoice creation, editing and deletion.
- Invoice search and pagination.
- PostgreSQL database integration.
- Client-side and server-side form validation.
- Error handling and custom 404 pages.
- Responsive layout and navigation.
- Page metadata and accessibility improvements.

## Project Structure

```text
nextjs-dashboard/
├── app/
│   ├── dashboard/
│   ├── lib/
│   ├── login/
│   ├── query/
│   ├── seed/
│   └── ui/
├── public/
├── auth.ts
├── auth.config.ts
├── proxy.ts
├── package.json
└── README.md
```

- **`app/dashboard/`** – Dashboard overview, invoices and customers pages.
- **`app/lib/`** – Database queries, data definitions and Server Actions.
- **`app/login/`** – Login page.
- **`app/query/` and `app/seed/`** – Database query and seeding routes.
- **`app/ui/`** – Reusable UI components, including cards, tables, forms and charts.
- **`public/`** – Static assets, images and icons.
- **`auth.ts` and `auth.config.ts`** – Authentication logic and configuration.
- **`proxy.ts`** – Route protection and authentication checks.
- **`package.json`** – Project dependencies and available scripts.

## Running the Application Locally

### Prerequisites

- [Node.js](https://nodejs.org/)
- [pnpm](https://pnpm.io/)
- A configured PostgreSQL database (the project uses Neon).

### Installation

1. Clone the repository:

```bash
git clone https://github.com/ZeljkaZ/Final-Project-Website-Development-2.git
```

2. Navigate to the project directory:

```bash
cd Final-Project-Website-Development-2
```

3. Install the dependencies:

```bash
pnpm install
```

4. Create a `.env` file using `.env.example` as a template. Add the required PostgreSQL connection variables and an authentication secret. The actual environment variables and credentials are not included in the repository.

5. Start the development server:

```bash
pnpm exec next dev --webpack
```

6. Open [http://localhost:3000](http://localhost:3000) in your browser.

**Note:** A configured PostgreSQL database is required for the dashboard and authentication features to work correctly.

## References

- [Next.js Learn – Dashboard App](https://nextjs.org/learn/dashboard-app)
- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Documentation](https://vercel.com/docs)
