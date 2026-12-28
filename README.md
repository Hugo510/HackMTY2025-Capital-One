# HackMTY 2025 · Capital One

## Challenge

How could technology help people manage personal finances, reduce debt and receive financial advice tailored to their circumstances using AI?

## What we built

The prototype puts account balances, spending and budgets in a mobile dashboard. A user can open the voice-entry dialog, type what they would say about a purchase and review the text before submitting it. Expo sends the transcript to Supabase with processed set to false. This is the handoff point for future speech recognition and personalized advice. The demo does not generate a debt repayment plan.

## Architecture

The mobile client uses Expo, React Native and TypeScript. The separate Express API exposes health, authentication and current-user routes. Prisma models accounts, categories, transactions, budgets and alerts in MySQL. You can explore the API and the mobile client independently.

## Local development

1. In **backend/** run npm ci. Copy .env.example to .env and configure a disposable local MySQL database. Run npm run prisma:gen, npm run prisma:migrate, then npm run dev. Check GET /health and run npm test for the Vitest suite.
2. In **mobile/** run npm ci. Set EXPO_PUBLIC_SUPABASE_URL and EXPO_PUBLIC_SUPABASE_ANON_KEY for a development project in .env.local. Review the migrations in supabase/ before applying them to that project. Run npm run dev and open the Expo link. Run npm run typecheck to check the client.
3. Open the accounts tab and choose “Agregar por Voz”. Enter a sample expense and check the new row in voice_entries.
