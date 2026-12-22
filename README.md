# Career Intelligence AI

An AI-assisted career development platform that helps learners understand their current skills, identify gaps for a target role, plan focused learning, and prepare for applications and interviews.

**Live application:** [career-intelligence-ai-six.vercel.app](https://career-intelligence-ai-six.vercel.app)

## Application preview

![CareerIntel landing page preview](images/careerintel-landing.webp)

The preview above shows the public landing page. Sign in to explore personalized learner features.

## What it does

- **Learner profile and onboarding** — capture education details, current year, skills, experience, and target role.
- **Skill-gap analysis** — compare a learner's self-assessed skill levels with role-specific skill requirements and calculate a readiness score.
- **Personalized learning roadmap** — turn priority skill gaps into structured foundation, practice, and project phases, with progress tracking.
- **Resume analysis** — submit resume text or upload a PDF/DOCX file to review an ATS-oriented score, matched and missing keywords, detected sections, strengths, and suggestions.
- **AI mock interview coach** — generate role-focused technical questions at beginner, intermediate, or advanced difficulty and evaluate submitted answers with feedback.
- **Career mentor** — chat with a career guidance assistant using learner context and a curated set of career and skill knowledge.
- **Opportunity matching** — compare learner skills and target role against internship/project opportunities and show match details.
- **Daily learning support** — track learning missions and progress toward career readiness.

## Application flow

1. Create an account and complete the learner profile.
2. Choose a target career role and assess your skills.
3. Review the readiness dashboard and highest-priority skill gaps.
4. Follow the learning roadmap and record task progress.
5. Improve your resume, practice interviews, and explore matched opportunities.

## Technology stack

- **Frontend:** Next.js App Router, React, TypeScript, Tailwind CSS
- **Database:** MariaDB / MySQL with Prisma ORM and Prisma MariaDB adapter
- **Authentication:** Firebase Authentication and server-side session handling
- **AI:** Gemini API for mock-interview question generation and evaluation
- **Email:** Nodemailer for email-based verification
- **Document parsing:** unpdf for PDF text extraction and mammoth for DOCX text extraction

## Getting started

### Prerequisites

- Node.js and npm
- A MariaDB/MySQL database
- A Firebase project with the required Authentication providers configured
- SMTP credentials for email verification
- A Gemini API key for the AI mock-interview feature

### 1. Clone and install

```bash
git clone https://github.com/laxmanbontha123-ctrl/career-intelligence-ai.git
cd career-intelligence-ai
npm install
```

### 2. Configure environment variables

Create a local `.env.local` file in the project root. Add the values for your own services:

```env
DATABASE_URL=
SESSION_SECRET=

NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=

FIREBASE_ADMIN_PROJECT_ID=
FIREBASE_ADMIN_CLIENT_EMAIL=
FIREBASE_ADMIN_PRIVATE_KEY=

SMTP_USER=
SMTP_PASS=

GEMINI_API_KEY=
GEMINI_MODEL=
```

Use a MariaDB/MySQL connection URL for `DATABASE_URL`. Keep Firebase Admin credentials, SMTP credentials, the session secret, and AI API keys private. Do not commit `.env.local`.

### 3. Prepare the database

After configuring the database connection, apply the committed Prisma migrations and generate the Prisma client:

```bash
npx prisma migrate deploy
npx prisma generate
```

### 4. Run the application

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Useful commands

```bash
npm run lint
npm run build
npm run start
```

## Project structure

- `app/` — application pages and API routes
- `lib/` — authentication, database, resume extraction, and role-skill utilities
- `prisma/` — database schema and migrations
- `public/` — static assets

## Notes

- Resume upload currently accepts PDF and DOCX files up to 5 MB.
- The resume analyzer also accepts pasted resume text.
- AI interview generation requires a valid Gemini API key.
- Configure the Firebase and database services before expecting sign-in and personalized data features to work.

---

Built as a learning project focused on practical career preparation, full-stack development, and AI-assisted guidance.
