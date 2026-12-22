# CloudBeaver Labs

The site at `https://labs.mycloudbeaver.com`. The home page lists every lab course, and each course is a folder in this repository:

| Course | Folder | Address |
|---|---|---|
| AI Foundations Deep Dive | `ai-foundations-labs/` | `https://labs.mycloudbeaver.com/ai-foundations-labs/` |

## Add a course

1. Add a folder for the course, with an `index.md` home page.
2. In `_config.yml`, add a `defaults` entry for the folder with `layout: course`, the course title and its path, like the one for `ai-foundations-labs`.
3. Add the course to `_data/courses.yml`, so it shows on the home page.

Use relative links between pages (`Instructions/Labs/04a-speech.md`), so they work in a folder.

The pages under `Instructions/`, `Data/`, `naming-conventions.html` and `LICENSE-MICROSOFT.html` at the top level only redirect old AI Foundations Deep Dive links into `ai-foundations-labs/` (see `redirects.txt`).
