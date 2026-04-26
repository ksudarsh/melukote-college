# Melkote BSPSMS Contribution Page Brief

## Project Goal
Create a single authoritative HTML page for the Parakalamatham / BSPSMS context that can be embedded into WordPress and maintained over time as more facts are confirmed.

The page should:
- introduce Sri Lakshmi Hayagreeva Pre-University Arts College, Melkote
- highlight BSPSMS support to the institution
- use only image assets from this folder
- ignore all video files
- keep unknown or tentative facts visibly marked so they can be updated later

## Working Title
Sri Lakshmi Hayagreeva Pre-University Arts College, Melkote

## Audience
- devotees and disciples of Parakala Matha
- trustees and well-wishers of BSPSMS
- prospective contributors who want to understand the educational impact of current support

The page is not primarily aimed at admissions or student recruitment.

## Verified Facts To Use
The following facts are supported by public Parakalamatham pages and may be used in the HTML copy:

- The institution is referred to publicly as Lakshmi Hayagreeva Pre-University College / Sri Lakshmi Hayagreeva Pre-University Arts College at Melkote, Mandya District, Karnataka.
- BSPSMS support for `2024-25` includes:
  - mid-day meals for poor students attending the college from nearby villages
  - uniforms and miscellaneous annual operating costs
- The page may include a gentle appeal for continued support and future contributions.

### Source Notes
- `https://www.parakalamatham.org/bspsms/bspsms-activities-new/`
- `https://www.parakalamatham.org/plm-usa/mission/`

## Tentative Facts
These may be shown in the HTML, but they must be visibly labeled as tentative until confirmed:

- `Tentative: Established in 1984`
- `Tentative: Management taken over by the Trust in June 2005`

## Placeholder Contract
Use the following rules consistently in the page:

- Verified facts are written as normal prose.
- Tentative facts are prefixed with `Tentative:`.
- Unknown facts appear in square brackets.

Examples:
- `[To be confirmed: founding year]`
- `[To be confirmed: principal / key persons]`
- `[To be confirmed: exact student strength]`
- `[To be confirmed: additional BSPSMS support details]`
- `[To be confirmed: upload folder path]`

## Required Section Order
The HTML should be organized into clearly labeled editable blocks in this order:

1. Hero / title block
2. Institution overview
3. Achievements and student outcomes
4. BSPSMS support highlights
5. Student welfare and educational support
6. Digital learning and skill development
7. Campus and community context
8. Contribution appeal
9. Placeholder fact panel / update-needed notice

## Style Direction
- fully styled in a single HTML file
- clean modern presentation with devotional / heritage-adjacent color palette
- English-first content with selective Kannada references
- responsive layout suitable for WordPress embedding
- no dependency on JavaScript
- no dependency on WordPress-generated image sizes

## WordPress Embedding Assumptions
- HTML references image files using a fixed placeholder base path: `PLACEHOLDER_FOLDER`
- every image reference uses the final cleaned filename
- user will upload images using the final filenames
- HTML is the authoritative source file for later iterations
- sections are separated with HTML comments to support copy / edit / reorder workflows

## Asset Rules
- Ignore:
  - `Making Video-.mp4`
  - `WhatsApp Video 2026-04-23 at 10.51.35 AM.mp4`
- Rename image files only
- Keep filenames lowercase, hyphenated, and upload-safe

## Image Manifest

| Original Filename | Final Filename | Intended Use | Suggested Alt Text |
| --- | --- | --- | --- |
| WhatsApp Image 2026-04-23 at 10.49.45 AM.jpeg | melkote-college-results-2025-26.jpg | Achievements section | Student achievement poster for the 2025-26 academic year |
| WhatsApp Image 2026-04-23 at 10.51.36 AM.jpeg | melkote-college-event-poster.jpg | Context / supplementary gallery | Kannada event poster connected to the college community |
| WhatsApp Image 2026-04-23 at 10.51.36 AM (1).jpeg | melkote-college-brochure.jpg | Overview / supplementary gallery | Printed Kannada brochure showing the institution and community event details |
| WhatsApp Image 2026-04-23 at 10.51.37 AM.jpeg | melkote-college-signboard.jpg | Overview section | Signboard of Sri Lakshmi Hayagreeva PU College, Melkote |
| WhatsApp Image 2026-04-23 at 10.51.51 AM.jpeg | melkote-college-campus-front.jpg | Hero / campus section | Front view of the college building at Melkote |
| WhatsApp Image 2026-04-23 at 10.51.51 AM (1).jpeg | melkote-college-student-support-01.jpg | Student welfare section | Distribution of educational support materials to students |
| WhatsApp Image 2026-04-23 at 10.51.52 AM.jpeg | melkote-college-student-support-02.jpg | Student welfare section | Students with support materials inside a classroom |
| WhatsApp Image 2026-04-23 at 10.51.52 AM (1).jpeg | melkote-college-computer-lab.jpg | Skill development section | Students using computers in the digital learning lab |
| WhatsApp Image 2026-04-23 at 10.51.53 AM.jpeg | melkote-college-classroom.jpg | Overview / campus life section | Classroom view with students seated for instruction |
| WhatsApp Image 2026-04-23 at 10.51.53 AM (1).jpeg | melkote-college-meeting-01.jpg | Community section | Institutional gathering with faculty and guests |
| WhatsApp Image 2026-04-23 at 10.51.53 AM (2).jpeg | melkote-college-meeting-02.jpg | Community section | Meeting scene with staff or guests in the classroom |
| WhatsApp Image 2026-04-23 at 10.51.53 AM (3).jpeg | melkote-college-address-01.jpg | Community section | Speaker addressing students and attendees |
| WhatsApp Image 2026-04-23 at 10.52.01 AM-02.jpeg | melkote-college-computer-lab-wide.jpg | Skill development section | Wide view of students in the computer lab |

## Copy Boundaries
The HTML copy may state only:
- what is visible in the photos
- what is supported by the Parakalamatham source pages
- clearly marked tentative details
- clearly visible placeholders for missing information

The HTML copy should not invent:
- exact student counts
- exact founding facts unless marked tentative
- names of principal / teachers / trustees unless provided or confirmed
- exact donation mechanics unless later supplied

## Deliverables
- `Requirements.md` as this maintenance brief
- `melkote-college-page.html` as the authoritative styled deliverable
- renamed image files in this folder using the manifest above
