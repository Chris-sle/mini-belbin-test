# Enkel Belbin‑stil test (Vue 3 + Vite)

Liten testapp i Vue 3 (Vite) som viser en enkel Belbin‑liknende test. Appen bruker komponentene:
- src/components/Question.vue
- src/components/Result.vue
Spørsmål og poeng finnes i: src/data/questions.json

Krav
- Node.js (14+ anbefalt)
- npm eller pnpm eller yarn

Raskstart
1. Klon / opprett repo og gå til mappen:
   git clone <repo-url>
   cd <repo-mappe>

2. Installer avhengigheter:
   npm install

3. Start dev-server:
   npm run dev

4. Lage produksjonsbygget:
   npm run build

5. Preview produksjonsbygget:
   npm run preview

Prosjekstruktur (relevant)
- src/
  - App.vue
  - main.js
  - data/
    - questions.json
  - components/
    - Question.vue
    - Result.vue

Tilpasninger
- Rediger spørsmål og poeng i src/data/questions.json.
- Tekster og layout finnes i komponentene; bytt ut eller oversett etter behov.