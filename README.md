# FormCraft — OAU Forms as a Service

> Standardized Forms as a Service for Great Ife.

FormCraft is a web app for building intelligent forms for the Obafemi Awolowo University community — course evaluations, departmental clearances, academic surveys and administrative polling. Think Google Forms, rebuilt for OAU, with AI doing the heavy lifting.

🔗 **Live demo:** https://formcraft-pi.vercel.app/

## What it does

- **Gemini Prompt-to-Form Engine** — describe the questionnaire you need in one prompt and Gemini architects the whole form.
- **Drag-and-drop form builder** — sortable question cards; add, reorder and edit questions visually.
- **8 question types** — short answer, email, matric number, multiple choice, checkbox, dropdown, date and file upload. Matric number is OAU-specific.
- **Domain-locked authentication** — sign-in is restricted to `@student.oauife.edu.ng` and `@oauife.edu.ng` accounts.
- **Direct Tabular & Visual Analytics** — responses in tables and distribution charts, with instant CSV export.
- **Gemini Qualitative Synthesizer** — turns open-ended reviews into structured executive summaries.
- **Institutional templates** — Blank Canvas, Course & Lecturer Evaluation, Departmental Clearance Verification, Final Year Project Research Survey.

Forms already running on the platform include Departmental Clearance & Dues Verification, the Undergraduate Final Year Project Research Survey, and the WAUG 2026 Volunteer Registration Form.

## Tech stack

- **Next.js** + **TypeScript**
- **Prisma** — forms store their fields as JSON
- **Google Gemini** — form generation and response insights
- **Tailwind CSS**
- **dnd-kit** — drag-and-drop sortable question cards

## Getting started

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

You'll need your own environment variables for the database, Google OAuth and the Gemini API key. Check for a `.env.example` in the repo if one is present.

## Project status

Built by Peace Adeolu Ogunbowale ([Sai-peace](https://github.com/Sai-peace)), Computer Engineering, Obafemi Awolowo University. Actively developed — recent work includes hardened Gemini JSON parsing, multi-model fallback, and domain-locked auth for staff and student accounts.
