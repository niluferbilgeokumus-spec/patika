# Patika

An AI-assisted personal planner and life roadmap website. The interface is in Turkish. *Patika* means "path" in Turkish.

Most planners ask how you want to fill your time. Patika also asks who you want to become, and helps you plan the way there.

## Features

### Three ways to plan
- **My day:** an hour-by-hour schedule or a simple to-do list for today.
- **My week:** tasks spread across the next seven days, timed or untimed.
- **Long journey:** a personal roadmap covering 1 month, 3 months, 6 months or 1 year.

Daily and weekly plans can also include unfinished steps from the roadmap.

### Guided self-discovery
14 short questions, shown one at a time, mostly answered with a single tap:

| Section | What it covers |
| --- | --- |
| My life now | Occupation, satisfaction in five life areas, free time |
| My dream life | Areas to change, qualities to gain, a typical day one year from now |
| My goals | Concrete goal, sign of success, past attempts |
| About me | Obstacles, weekly time available, most productive hours |
| My journey | Roadmap length, guidance style |

If the answers are not enough for a personal plan, the AI can ask one follow-up question.

### Personal roadmap
- A summary of the gap between where you are and where you want to be
- Stages with estimated duration, development area, habit and tasks
- A winding path view
- Changes on request (for example, "make the first stage lighter") or a new duration

### Step-by-step guidance
Every task has a **Yol göster** ("Guide me") button. The AI first asks a question to understand your situation, then gives ideas or a step-by-step plan. For example, it asks which field interests you before suggesting projects, or about your experience before outlining a gym routine.

### Goals and progress
Goals are listed on their own page. Roadmap tasks can be ticked off and tracked with a progress bar.

## Pages

| Page | Turkish label |
| --- | --- |
| Home | Ana sayfa |
| My day | Günüm |
| My week | Haftam |
| Self-discovery | Kendini keşfet |
| My roadmap | Yol haritam |
| My goals | Hedeflerim |
| My progress | İlerlemem |

## Tech

- A single `index.html` file with plain HTML, CSS and JavaScript
- No framework and no build step
- Google Fonts: Fraunces and Figtree
- Responsive layout with light and dark themes
- "Sunset" color palette

On claude.ai the page uses the Artifact runtime: `sample` for AI responses, and `db` and `user` for private per-user storage.

## Running it

Open `index.html` in a browser.

## Limitations

- AI features (roadmap, day and week plans, guidance) **work only in the claude.ai version**. In this standalone file they are unavailable.
- In the standalone file, answers and ticks are stored only in the browser (`localStorage`).
- Publishing it independently requires a backend, user accounts and an AI API. API keys must stay on the server, never in `index.html`.

## Privacy

On claude.ai, answers are saved in a private per-user space and sent to the AI to generate plans.

## Disclaimer

AI suggestions can be wrong. They are not medical or psychological advice.

## Roadmap

- [ ] Independent hosting with a backend and AI API
- [ ] User accounts
- [ ] English interface
