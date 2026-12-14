# Course notes: decisions every unit follows

Read this before building or changing any unit. These are the instructor's decisions. Match them exactly.

## Names

| Use | Never use |
|---|---|
| Creating with Generative AI | Any university course number or university name |
| GenAI (for generative models) | "AI" when you mean generative models specifically |
| Unit Journal | Lab Notebook |
| In-Class AI Lab Sprint | Lab (for anything else) |
| Prompt Practice (journal section) | GenAI Lab |
| Weekly Project | Project (alone) |
| Capstone Project, Capstone Milestone 1 and 2, Capstone Final, Capstone Brief | Course project, Final Project, Project Milestone |
| Guide | Used only for a unit's consolidated readings |

## Calendar

- Week 0 opens Wednesday, January 6. Getting Started work is due Tuesday, January 12, 11:59 PM JST.
- Classes run seven weeks, Wednesday, January 13, to Tuesday, March 2. Each week runs Wednesday through Tuesday. Class meets live every Wednesday.
- **All deadlines are Japan Standard Time (JST). Never Eastern Time.**
- Unit Journal, Quiz, and project work for a unit are due the following Wednesday at 11:59 PM JST. AI Lab Sprints are due 11:59 PM JST on class day.
- Week 7 Unit Journal and Quiz are due Tuesday, March 2.

| Week | Dates | Topic | Project item, due |
|---|---|---|---|
| 0 | Jan 6 to 12 | Start Here | None |
| 1 | Jan 13 to 19 | Introduction to GenAI | Weekly Project 1: Choose Your Capstone and Capstone Brief, Jan 20 |
| 2 | Jan 20 to 26 | LLMs and Prompt Engineering | Weekly Project 2: Text Artifacts, Jan 27 |
| 3 | Jan 27 to Feb 2 | Content Creation: Text | Capstone Milestone 1: Proposal, Feb 3 |
| 4 | Feb 3 to 9 | Audio, Visuals, and Design | Weekly Project 3: Image and Audio Artifacts, Feb 10 |
| 5 | Feb 10 to 16 | GenAI and Cybersecurity | Capstone Milestone 2: Draft Capstone (with verification and risk check), Feb 17 |
| 6 | Feb 17 to 23 | Foundation Models | Capstone Final, Feb 24 |
| 7 | Feb 24 to Mar 2 | The Future of LLMs and GenAI | Live Capstone presentations in class Feb 24 |

No Weekly Project is due in a Milestone week.

## Grading (1000 points)

| Category | Items | Counts up to | Can miss | Late rule |
|---|---|---|---|---|
| Getting Started | Intro Discussion 20, Scavenger Hunt 15, Unit 0 Journal 15 | 50 | 0 | Accepted to Jan 20 for late joiners |
| Unit Journals | 7 x 40 | 200 | 2 | On time or zero |
| In-Class AI Lab Sprints | 7 x 40, graded on completion | 200 | 2 | Done in class, no make-ups |
| Quizzes | 7 x 30 | 150 | 2 | Quiz closes at due date |
| Weekly Projects | 3 x 50 | 100 | 1 | Minus 3 points per day, nothing after Feb 24 |
| Capstone Milestones | 2 x 50 | 100 | 0 | Minus 3 points per day, nothing after Feb 24 |
| Capstone Final | 1 | 200 | 0 | Not accepted late |

The instructor counts each category up to its cap. LEO shows the full points available; pages tell students to ignore that number.

## Every unit has

1. **Introduction page** (landing page): week and dates line, title, a concrete hook, "The skill you'll build" box, "Carry this question through the week" box, numbered "Work through the unit in this order" steps, "This week's deadlines (all times JST)" table.
2. **Video**: the instructor makes it (NotebookLM, from the Guide).
3. **Guide**: the unit's readings consolidated into one plain-language page. Target under 1 hour including videos. Watch boxes for videos, numbered sections, key terms, APA references.
4. **Unit Journal** (Word, submitted as PDF): read-then-answer questions that follow the Guide section by section, plus a short Reflection. **No more than 1 hour.** Questions cover only what the Guide teaches. Nothing new: hands-on tool activities belong in class (the AI Lab Sprint).
5. **Quiz** on the Guide.
6. **In-Class AI Lab Sprint**: group task during the Wednesday class.
7. **Weekly Project** or **Capstone Milestone** that builds the student's capstone.

## Capstone

- Four tracks: Marketing Campaign, Public Awareness Campaign, Training Module, Creative Work. Same five artifacts, steps, Prompt Log, report, presentation, and rubric for every track.
- Five artifacts: A1 main text (300 to 600 words), A2 short text set (3+), A3 main image, A4 image set (2+), A5 audio (30 to 90 seconds). Video optional.
- Students may change track or topic once, up to Milestone 1.
- Capstone Final is presented live in class on Feb 24, 5 minutes plus 2 minutes of questions.

## Two versions of every page

Each page exists in two versions. Build both whenever a page states outcomes or objectives.

| | LMS version (LEO) | GitHub version (this repository) |
|---|---|---|
| Course name | The university course number and title | Creating with Generative AI |
| Course outcomes and unit learning objectives | The university's exact wording, numbered as the university numbers them | The instructor's own words and framing |
| Where it lives | The instructor's LMS copies only. Never committed here. | This repository |

GitHub versions carry **no points and no due dates**. Remove grading tables, point values, deadline tables, late rules, and dated week lines. The LMS version keeps them.

Everything else on the page (hook, Guide content, steps, design) is the same in both versions.

The GitHub framing of the course outcomes:

1. Explain how GenAI works well enough to predict where it will go wrong.
2. Direct GenAI to make what you need: detailed prompts for text, images, and audio, revised until the result fits the audience.
3. Check everything GenAI gives you before you use it: facts, sources, images, bias, and risk.
4. Decide when GenAI helps and when it hurts, at work, in your community, and at home.

Unit objectives in GitHub versions follow the same style: plain language, a verb the student can do, and why it matters in their life.

Quizzes, exams, and quiz banks are never committed to this repository.

## How the repository is used

- This repository is the instructor's master copy, not a student site.
- Course pages are copied and pasted into the LMS. They follow the page build rules below.
- Interactive pages (simulations, interactive AI Lab Sprints, the mind map) use JavaScript, are hosted on GitHub Pages, and are linked from the LMS. Add each one to the GitHub Pages table in `README.md`.
- Word files are master copies uploaded to the LMS.

## Page build rules

- **Inline styles only. No `<style>` blocks and no `<script>` in pages meant for LEO.** LEO strips them.
- Clickable content uses `<details>` and `<summary>` with inline styles.
- Interactive pages that need JavaScript (like the mind map) are standalone files hosted on GitHub Pages and linked from the LMS, never pasted.
- Colors: red `#a30606` for headings and accents, gold `#fdbd38` for table headers, pale gold `#fff8e6` callouts, pale blue `#f1f5fb` callouts, borders `#d3d9e3`, gray text `#6e7376`.
- Font: Lato, Segoe UI, Arial. Body 16px. Max width 860px.

## Writing style

Direct and declarative. Short sentences mixed with longer ones. Lead with the claim. No hedging, no filler, no em dashes. Concrete everyday examples, often from military life in Japan. Students are adult, mostly military-affiliated, with little math background.

## Every assignment teaches prompting

Student-facing prompts are detailed enough to teach prompting. The last step of any GenAI activity is the student checking the output without the tool.
