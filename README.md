# Creating with Generative AI: instructor master copy

This repository is the instructor's master copy of the course. It is not where students read the course.

- **Course pages** (`introduction.html`, `guide.html`, and the other plain pages) are copied and pasted into each unit in the LMS. They use inline styles only and no JavaScript, so they survive the LMS editor.
- **Interactive pages** (simulations, interactive AI Lab Sprints, the AI mind map) need JavaScript. They are hosted here on GitHub Pages, and the LMS links to them. Students open them through those links.
- **Word files** (Unit Journals, the Syllabus Scavenger Hunt) are kept here as master copies and uploaded to the LMS.

The LMS versions of pages, which use the university's exact course outcomes and unit objectives, are kept in the instructor's LMS and are not stored here. Quizzes and exams are never stored here.

See `COURSE-NOTES.md` for every course decision and the rules for building new units.

## Structure

```
COURSE-NOTES.md                 Course decisions and build rules (read first)
index.html                      Instructor index of every file
course/
  graded-assignments.html       Copy into LMS: grading, due dates, late policies
capstone/
  capstone-project-outline.html Copy into LMS: tracks, artifacts, steps, rubric
unit-0/                         Start Here (before the first class)
  introduction.html             Copy into LMS
  guide.html                    Copy into LMS
  introduction-discussion.html  Copy into LMS
  unit-0-journal.docx           Upload to LMS
  syllabus-scavenger-hunt.docx  Upload to LMS
  ai-mind-map.html              Interactive: link from LMS
  ai-fundamentals-review-map.html  Interactive: link from LMS
unit-1/ ... unit-7/             One folder per unit, same pattern
```

## Two kinds of HTML

| Kind | How it reaches students | Rules |
|---|---|---|
| Course page | Copy and paste into the LMS page editor | Inline styles only. No `<style>`, no `<script>`. Clickable content uses `<details>` and `<summary>`. |
| Interactive page | Link from the LMS to its GitHub Pages address | JavaScript allowed. Must work on its own, with no other files. |

Interactive pages are named for what they are, such as `ai-mind-map.html` or `sprint-1-interactive.html`.

## GitHub Pages addresses for interactive pages

Turn on Pages once: Settings > Pages > Deploy from a branch > `main` / root.

| Page | Link to put in the LMS |
|---|---|
| AI mind map (Unit 0) | https://cynthialmcginnis.github.io/creating-with-genai/unit-0/ai-mind-map.html |
| AI Fundamentals in Review map (Unit 0) | https://cynthialmcginnis.github.io/creating-with-genai/unit-0/ai-fundamentals-review-map.html |
| Inside a GenAI Tool (Unit 3) | https://cynthialmcginnis.github.io/creating-with-genai/unit-3/genai-tool-layers.html |

Add a row here each time a unit adds an interactive page.

## Note on visibility

This repository is public, so anyone with the address can see every file here, including the course pages. GitHub Pages on a private repository requires a paid GitHub plan.

## Author

Cynthia McGinnis. All rights reserved.
