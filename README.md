# BloomSharp

**A platform where beginners check whether they're ready for a junior developer job.**

## The problem
After finishing a course, new developers don't know if their knowledge is
enough for a junior position. Tutorials teach, but they rarely measure.
BloomSharp gives a structured path through a technology (for example
Backend → C#), tests each topic, and shows honest progress.

## How it works
1. Pick a track (Backend) and a technology (C#).
2. Go through an ordered list of topics, from fundamentals to advanced.
3. For each topic, read the study materials or take a 10-question test
   (single choice, many questions include code snippets).
4. Score 70% or higher to pass the topic and unlock the next one.
5. See your results with explanations, track overall progress, and earn
   a "Junior Ready" badge after finishing all topics.

## Key engineering decisions
- **Server-side test integrity:** the server picks and stores the questions
  for each attempt, never sends correct answers to the client before submit,
  and rejects forged question or option IDs.
- **Server-side topic locking:** locked topics are inaccessible even via direct URL.
- **Randomized tests:** each attempt draws a new random set from the topic's
  question pool, with shuffled options.
- **Computed progress:** progress is calculated from attempts, so it stays
  correct when content changes.
- **Unit-tested core logic:** grading, unlock rules and progress calculation.

## Tech stack
- .NET 10, C#, Clean Architecture (Domain / Application / Infrastructure / Web)
- Blazor Web App (Interactive Server), MudBlazor
- ASP.NET Core Identity (cookie authentication)
- Entity Framework Core, SQLite (PostgreSQL-ready)
- FluentValidation, Markdig (markdown study materials)
- xUnit

## Getting started
```bash
git clone <repo-url>
cd BloomSharp
dotnet run --project BloomSharp.Web
```
The database is created and seeded with starter content on first run.

## Roadmap
Admin panel, more tracks, multi-choice and coding questions, timed tests,
certificates, AI-generated explanations.
