# EZcook (project setup)

Cook with what you already have. This folder holds only the project setup. Feature code (pantry, matching, shopping list) starts in week 8 of the plan.

## Setup (first time)

1. Install Node.js (LTS) from nodejs.org.
2. In this folder, run: `npm install`
3. Start the app: `npm run dev`, then open the link it shows.
4. Build for deployment: `npm run build`

## Put it on GitHub

1. Create an empty repository named `ezcook` on github.com (no README).
2. In this folder, run:

   git init
   git add .
   git commit -m "Project setup"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/ezcook.git
   git push -u origin main

## Team rules

- One branch per feature, merged to `main` after testing.
- Keep matching rules in their own file, not in the screens, so they can be tested.
- Log setup issues in the progress tracker.

## Planned

- Week 8 onward: pantry, matching, shopping list.
- Later: login and database (Supabase), recipe sharing, Vercel deployment, Android APK.
