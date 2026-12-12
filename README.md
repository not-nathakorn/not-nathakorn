# Hi, I'm Na-thakorn Phikromsuk 👋

**Full-Stack Developer** building apps and web platforms that solve real-world problems.

## Tech stack

- **Web:** HTML · React · Next.js · TypeScript · JavaScript · Tailwind CSS · Node.js
- **Mobile:** Swift (iOS) · Flutter · Dart
- **Languages:** C · C++ · C# · Python
- **Data & backend:** PostgreSQL · Supabase
- **IoT & embedded:** IoT projects and hands-on microcontroller work
- **Tools:** Git

## Selected work

- **Arrived** (iOS) - family location sharing with arrival alerts and SOS
- **Compare Now** (iOS) - product price comparison
- **Mekha Space** (iOS)
- **Harngun** (iOS) - split the bill: who pays how much
- **Class (CodeX-TH)** - online classroom platform for teachers and students
- **Project Hub** - more projects and details

## How I approach security

When I build on Supabase / PostgreSQL, I try to follow these habits:

- **Least privilege:** each role gets only the access it needs. Public (`anon`) access is removed by default and opened only on purpose.
- **Row Level Security on every exposed table:** deny by default, and write policies around `auth.uid()` or a role instead of a blanket `true`.
- **Locked-down functions (RPC):** sensitive functions are callable only by authenticated users or admins, never by anonymous visitors.
- **Audit trail:** triggers record who changed what, with the old and new values, so changes can be traced back.
- **Regular re-checks:** I re-run permission and RLS checks every so often, review who has admin access, and look for orphaned foreign-key data.

## Education

- **M.Ed. in Innovation, Technology & Learning Sciences**, Khon Kaen University (2025-present)
- **B.Sc. in Information & Communication Technology**, Prince of Songkla University, Hat Yai Campus (2021-2024)

## Contact

- Portfolio: https://pph.codex-th.com
- Email: codex-studio@outlook.com
