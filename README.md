# Muleta Habte Education

Personal online education platform for KG–Grade 8.

## Phase 1 included
- Responsive public-facing homepage.
- Course and grade landing sections.
- Study-material and learning-feature sections.
- Mobile navigation.
- Initial D1 database schema.
- Cloudflare Worker API starter with health and published-course endpoints.

## Important status
This is the initial foundation, not a complete production LMS. Student login, teacher/admin portals, file uploads, examinations, parent access and AI tutoring are not active yet. Do not collect real student data until authentication, authorization, privacy controls, backups and testing are completed.

## Project separation and data protection
- Use a NEW GitHub repository for this project.
- Use a NEW Cloudflare Pages project, Worker and D1 database.
- Do not connect this project to the existing GMG Academy repository or database.
- Keep credentials and API secrets out of GitHub.
- Back up before each database migration.

## Local preview
Open `index.html` in a browser, or serve the folder with any static local web server.

## Cloudflare deployment outline
1. Create a new GitHub repository named `muleta-habte-education`.
2. Upload this project folder.
3. In Cloudflare Pages, create a NEW project connected to that repository.
4. Use the repository root as the build directory; no build command is required for this static starter.
5. Create a NEW D1 database for this project and apply `database/schema.sql`.
6. Deploy the Worker separately and bind its NEW D1 database as `DB`.
7. Add and verify `muletahabte.com` in Cloudflare DNS, then attach it to the Pages project.
8. Test HTTPS, mobile layout, API health and access controls before publishing student accounts.

## Next development stage
Implement secure authentication and role-based access, then teacher content management and student course enrolment. Use reviewed password hashing, secure session cookies, CSRF protections, rate limiting, input validation and server-side authorization.
