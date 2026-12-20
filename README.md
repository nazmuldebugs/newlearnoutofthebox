<div align="center">

# 🎓 LearnOutOfBox

**A full-featured Learning Management System (LMS) for instructors and students.**

![Next JS](https://img.shields.io/badge/Next-black?style=for-the-badge&logo=next.js&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-A52A2A.svg?style=for-the-badge&logo=mongoose&logoColor=white)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-5469d4?style=for-the-badge&logo=stripe&logoColor=white)

[🚀 Live Demo](https://learnoutofbox.vercel.app)

</div>

![LearnOutOfBox Banner](./public/LearnOutOfBox%20Banner.png)

---

## 📖 Overview

LearnOutOfBox is a full-stack LMS web application built with Next.js. Instructors can create and manage courses, modules, lessons, quizzes and skill assessments, and track revenue with charts. Students can enroll in courses, learn through structured lessons, track their progress, take quizzes and assessments, ask questions, and download a certificate after completing a course.

Both roles receive email notifications when a student enrolls in a course.

## 📸 Screenshots

| Home and Courses Page | Course Details |
| --- | --- |
| ![Home](./home.png) | ![Course](./course.png) |

## ⚡ Main Features

### 🧑🏻‍🏫 Instructor

- **Add, delete, publish or hide** courses, modules and lessons individually.
- **Update** course data independently.
- **Drag and drop** to reorder modules and lessons.
- **Add quizzes** to a course so students can test their learning.
- **Filter and search** created courses, and view details such as reviews and enrollments (with search and filter for enrolled students).
- **Create, update, delete, publish or hide** skill assessments, and filter or search them.
- **Analyze revenue** and other information with pie and bar charts.

### 🧑🏻‍🎓 Student

- A dedicated page for **enrolled courses and progress**: completed modules, quizzes taken, marks and a progress bar.
- Learn through **structured modules and lessons** while progress is tracked.
- **Ask questions or comment** in specific lessons, and upvote important questions.
- **Take course quizzes** to test learning.
- **Download a certificate** and **review the course** after completing it.
- **Take skill assessments** in different topics to measure and improve skills.

### 🌐 Common

- **Register or log in** as an instructor or a student.
- **Update personal information**, including password and profile picture.
- Courses page with **filtering, searching and pagination**.
- Course details: overview, curriculum, instructor details and testimonials.
- **Email notification** to both the instructor and the student on course enrollment.

## 🛠️ Main Technologies

| Technology | Used for |
| --- | --- |
| **Next.js 14** | Full-stack React framework (pages, routing and server code) |
| **Tailwind CSS and shadcn/ui** | Styling and ready-made accessible UI components |
| **MongoDB and Mongoose** | Database and data models |
| **Auth.js (next-auth v5)** | Registration, login and sessions |
| **Stripe** | Paid course checkout |
| **Resend** | Sending enrollment emails |
| **React Hook Form and Zod** | Forms and validation |
| **TanStack Table** | Searchable, filterable data tables |
| **Recharts** | Pie and bar charts on the instructor dashboard |
| **Vercel** | Hosting the live app |

## 📦 Dependencies

### Core

| Package | Version | Purpose |
| --- | --- | --- |
| `next` | ^14.2.3 | Framework |
| `react` / `react-dom` | ^18 | UI library |
| `mongoose` | ^8.5.1 | MongoDB models and queries |
| `next-auth` | ^5.0.0-beta.19 | Authentication |
| `@auth/mongodb-adapter` | ^3.4.1 | Stores auth data in MongoDB |
| `bcryptjs` | ^2.4.3 | Password hashing |

### Payments and email

| Package | Version | Purpose |
| --- | --- | --- |
| `stripe` | ^15.11.0 | Payment processing on the server |
| `@stripe/stripe-js` | ^3.5.0 | Stripe on the client |
| `resend` | ^3.3.0 | Sending emails |

### Forms and data

| Package | Version | Purpose |
| --- | --- | --- |
| `react-hook-form` | ^7.52.1 | Form handling |
| `zod` | ^3.23.8 | Input validation |
| `@hookform/resolvers` | ^3.6.0 | Connects Zod with React Hook Form |
| `@tanstack/react-table` | ^8.17.3 | Data tables with search and filter |
| `recharts` | ^2.12.7 | Charts |
| `date-fns` | ^3.6.0 | Date formatting |

### Learning experience

| Package | Version | Purpose |
| --- | --- | --- |
| `@hello-pangea/dnd` | ^16.6.0 | Drag and drop to reorder modules and lessons |
| `react-quill` | ^2.0.0 | Rich text editor |
| `react-player` | ^2.16.0 | Playing lesson videos |
| `react-dropzone` | ^14.2.3 | File and image upload area |
| `pdf-lib` and `@pdf-lib/fontkit` | ^1.17.1 / ^1.1.1 | Generating the downloadable PDF certificate |
| `react-confetti` | ^6.1.0 | Celebration effect |

### UI and styling

| Package | Version | Purpose |
| --- | --- | --- |
| `@radix-ui/*` (accordion, avatar, checkbox, dialog, dropdown-menu, label, popover, progress, select, separator, slot, tabs) | various | Accessible components used by shadcn/ui |
| `tailwind-merge`, `clsx`, `class-variance-authority` | latest 2.x / 0.7 | Managing Tailwind class names |
| `tailwindcss-animate` | ^1.0.7 | Animations |
| `framer-motion` | ^11.5.4 | Smooth animations |
| `lucide-react` | ^0.390.0 | Icons |
| `sonner` | ^1.4.41 | Toast notifications |
| `next-themes` | ^0.3.0 | Light and dark theme |
| `embla-carousel-react` and `embla-carousel-autoplay` | ^8.1.x | Carousels |
| `react-day-picker`, `cmdk` | ^8.10.1 / ^1.0.0 | Date picker and command menu |

### Development

`tailwindcss`, `postcss`, `eslint` and `eslint-config-next`: styling setup and code quality checks.

## 🤔 Why These Technologies?

- **Next.js:** it combines frontend and backend in one project, with fast page loading, easy routing and simple deployment on Vercel.
- **MongoDB and Mongoose:** courses, modules, lessons and quizzes are nested data, which fits MongoDB documents well, and Mongoose adds structure and validation.
- **Auth.js (next-auth):** a trusted solution for login and sessions, so authentication does not have to be built from scratch. It also supports roles such as instructor and student.
- **Tailwind CSS and shadcn/ui:** fast, consistent and accessible UI without writing large CSS files.
- **Stripe:** a secure and widely used payment service, so card details are never handled by my own server.
- **React Hook Form and Zod:** easy form handling with clear, reusable validation rules.
- **Recharts and TanStack Table:** simple charts for revenue and powerful tables with search, filter and pagination.
- **@hello-pangea/dnd:** an easy way to build drag-and-drop reordering of modules and lessons.
- **Resend:** a simple API for sending enrollment emails.
- **Vercel:** free, quick deployment that works naturally with Next.js.

## 🧩 Challenges This Project Solves

- **One platform for teaching and learning:** instructors manage content and students learn in the same system.
- **Organizing course content:** modules and lessons can be created, hidden, published and reordered easily.
- **Tracking progress:** students can see completed modules, quiz marks and an overall progress bar, which keeps them motivated.
- **Testing knowledge:** quizzes and skill assessments let students measure what they learned.
- **Interaction in lessons:** question and comment sections with upvotes help students learn together.
- **Proof of learning:** a downloadable certificate is given after course completion.
- **Understanding performance:** charts help instructors analyze revenue and enrollments.
- **Keeping everyone informed:** email notifications are sent on every enrollment.

## 🔥 Challenges I Faced

### 1. Stripe checkout and enrolling after payment
- **Problem:** A student should only be enrolled in a course after the payment really succeeds.
- **Solution:** I created the Stripe checkout session on the server and enrolled the student only after the payment was confirmed, not just when the user returned to the site. The secret key stays on the server.
- **What I learned:** A redirect does not prove a payment, so the result must be verified on the server.

### 2. Drag and drop reordering of modules and lessons
- **Problem:** Reordering modules and lessons with `@hello-pangea/dnd` looked easy on screen, but the new order also had to be saved correctly in the database.
- **Solution:** After each drop, I updated the order in the UI first, then saved the new positions to the database.
- **What I learned:** Keeping the screen state and the saved data in sync is the hard part of drag and drop, not the dragging itself.

### 3. Calculating student progress
- **Problem:** Progress had to be calculated from completed lessons, modules and quizzes, and shown as a progress bar.
- **Solution:** I stored which lessons and quizzes each student completed and calculated the progress percentage from them.
- **What I learned:** Saving small pieces of data (what is completed) and calculating the result from them is simpler and safer than storing the percentage itself.

### 4. Sending emails with Resend
- **Problem:** Both the instructor and the student had to receive an email when someone enrolled in a course.
- **Solution:** I set up Resend with an API key and sent a separate email to each of them from the server after the enrollment.
- **What I learned:** API keys must stay in environment variables, and email sending should run on the server, not in the browser.

### 5. Understanding server components, client components and server actions
- **Problem:** In Next.js, it was confusing to know which code runs on the server and which in the browser, for example where hooks, event handlers and database calls are allowed.
- **Solution:** I used server components and server actions for data and database work, and client components (`"use client"`) only for interactive parts such as forms and drag and drop.
- **What I learned:** Keeping data work on the server and only interactive parts on the client makes the app faster and safer.

## 🔧 Run Locally

**Requirements:** [Node.js](https://nodejs.org/) 18 or newer, npm, a [MongoDB](https://www.mongodb.com/) database (local or Atlas), a [Stripe](https://stripe.com/) account and a [Resend](https://resend.com/) account.

1. **Clone the repository**

   ```bash
   git clone https://github.com/nazmuldebugs/newlearnoutofthebox.git
   cd newlearnoutofthebox
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Create a `.env.local` file** in the project root with values such as:

   - MongoDB connection string
   - Auth.js secret
   - Stripe secret key and public key
   - Resend API key
   - The base URL of the app (`http://localhost:3000`)

4. **Start the development server**

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

**Other scripts**

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Creates a production build |
| `npm run start` | Runs the production build |
| `npm run lint` | Checks the code with ESLint |

## 🔗 Links

- 🌐 Live demo: [learnoutofbox.vercel.app](https://learnoutofbox.vercel.app)
- 💻 Source code: [github.com/nazmuldebugs/newlearnoutofthebox](https://github.com/nazmuldebugs/newlearnoutofthebox)
- 📧 Contact: srshuvo6567@gmail.com
- 🔗 LinkedIn: [linkedin.com/in/nazmulhassanshuvo](https://www.linkedin.com/in/nazmulhassanshuvo)