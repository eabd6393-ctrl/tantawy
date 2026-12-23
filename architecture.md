# Architecture & Design

## Implementation direction
The site uses the initialized Manus-managed React 19 + TypeScript + Vite client, Express/tRPC server, Drizzle ORM and managed MySQL. This is the user-approved alternative to a self-hosted PHP stack. Durable platform entities are stored in MySQL; access to admin mutations is enforced server-side and student data is tied to the authenticated identity. The existing platform identity/session integration is used; Google sign-in is enabled through the platform provider integration if the account allows it.

The initial product scope focuses on a polished public Arabic RTL experience plus real database-backed educational content discovery and administrator content management. Email/password registration, email verification/reset and customer email delivery are not provided by Manus OAuth; these require a distinct custom-account implementation and mail-provider credentials and must not be represented as already working. Exam attempts and grading can be added as a later milestone; no fake results or fabricated usage totals will be shown. The supplied `ce (1).png` / `ce (2).png` were not present, so a generated technology illustration and a simple project favicon are used until the requested assets are supplied.

## Visual direction
Three considered directions:
- Editorial learning journal, tailored to the requested professional red/blue/white palette. (0.42)
- Modern digital classroom with product-dashboard motifs. (0.36)
- Warm classroom illustration with playful school colors. (0.22)

Chosen: editorial learning journal.

- **Design Movement:** Contemporary Arabic editorial design, with restrained SaaS dashboard details.
- **Core Principles:** clear Arabic reading rhythm; authentic education content; precise, calm hierarchy; warm human support without clutter.
- **Color Philosophy:** deep ink-blue signals confidence and study; bright cobalt identifies learning actions; a measured red is reserved for emphasis and key CTAs; white and pale blue-gray give the content room.
- **Layout Paradigm:** offset editorial hero, anchored to a vertical reading axis; broad content bands and asymmetric cards rather than a repetitive centered grid.
- **Signature Elements:** numbered grade markers; fine circuit lines; small red annotation bars paired with blue headers.
- **Interaction Philosophy:** explicit navigation and meaningful links; tactile card hover; useful active states; no fake submit buttons.
- **Animation:** restrained 180–260 ms transitions; reveal content with reduced-motion fallback; no looping decoration.
- **Typography System:** Cairo for headings and Tajawal for interface/body, with system sans-serif fallback; generous line height for Arabic.
- **Brand Essence:** structured computer-science learning for Arabic-speaking school and university learners. Personality: encouraging, precise, dependable.
- **Brand Voice:** concise, supportive, direct. Examples: «خطوة بخطوة، حتى تتقن الفكرة.» and «اختر مرحلتك وابدأ من الدرس المناسب لك.»
- **Wordmark & Logo:** compact blue open-book monogram with a red cursor point, alongside a two-line Arabic teacher/platform name.
- **Signature Brand Color:** cobalt blue `#1E5BCE`.

## App structure
- `client/src/pages/Home.tsx`: landing page with public sections and interactive navigation.
- `client/src/pages/Library.tsx`: stages/subjects/lectures/exams data discovery.
- `client/src/pages/Dashboard.tsx`: authenticated learner/admin overview.
- `client/src/pages/Admin.tsx`: role-gated content management.
- `client/src/pages/About.tsx`: identity and contact.
- `server/routers.ts` and `server/education.ts`: typed API and parameterized data operations.
- `drizzle/schema.ts` plus additive SQL migration: education content tables.
- `public/manus-routes.json`: registered stable client routes.

## Security & deployment
Use existing platform auth and tRPC protected procedures. The admin UI is convenience only; the server checks the application's persisted role and trusted owner identity before every admin mutation. Use validated inputs, ORM parameters, escaped React rendering, no secrets in client files, no unsafe upload surface. Student/private records are not public. Managed database schema is additive. Email/OAuth settings stay in platform config and external credentials are not invented.
