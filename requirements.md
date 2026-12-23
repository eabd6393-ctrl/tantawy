# Product Requirements

## User goals
Build an Arabic, fully RTL, responsive educational platform for computer-science teacher م / عبدالرحمن محمد طنطاوي عبدالله, with a polished red/blue/white identity. The interface must include exactly eight top-level navigation areas: home, stages, subjects, lectures, exams, results/notifications, about/contact, and sign-in/account. It must work well on desktop and mobile, include accessible search and useful states, and offer an optional dark mode.

The home experience introduces the teacher and service, links into primary/secondary/preparatory grades plus flexible Baccalaureate and university areas, and surfaces real platform content without fabricated student/exam statistics. Teacher contact links: `tel:01027627945`, WhatsApp `https://wa.me/201027627945`, and YouTube `https://www.youtube.com/@Mr.AbdelRahman.Mohammed` in a new tab.

Educational content is meant to be managed dynamically (stages, grades, subjects, lectures and exam summaries), not hard-coded into the interface. The admin area and any upload route must verify permissions server-side. Student records and results must be private to their owner. Empty data should use intentional empty states rather than fake samples.

The original brief calls for email/password registration, email verification/reset via SMTP, Google OAuth, detailed exam attempts/retakes, PDF upload and extensive administration. The user approved the Manus-managed React/Express + MySQL implementation instead of standalone PHP. Use the supported Manus identity and platform-managed login providers; do not claim email/password, customer-email verification/reset, or SMTP alerts work until separately implemented with credentials. Enable Google through the platform provider integration only if allowed for this project plan; do not hand-roll Google OAuth or invent credentials. The requested local images `ce (1).png` and `ce (2).png` were not included, so use an original non-personal hero visual and generated favicon mark as temporary substitutes.

## Acceptance for this build
- Refined RTL Arabic interface with responsive navigation and internal routes for the eight sections.
- Stable URLs and active nav state; working stage/subject/lecture/exam discovery and global query search.
- Accurate personal/contact links.
- MySQL-backed content schema and safe authenticated read/write API for educational management.
- Server-side admin checks and identity-scoped learner views; no frontend-only access control.
- Honest zero-data states and database-derived counts.
- Build/type checks and targeted backend tests pass; preview responds on the managed dev server.
- Clearly disclose provider/setup items that remain gated.
