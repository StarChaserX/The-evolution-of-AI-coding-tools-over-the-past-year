# AI Evaluation: Claude (Opus 5.5)

**Project:** The Evolution of AI Coding Tools Over the Past Year
**Course:** CEP146: Essential Tools for Programmer
**Group:** Matthew, Jackie, Zidian
**Evaluated:** December 14, 2026, at repo commit `c3953db`, plus the presentation video file (`1213__1_.mov`)

---

## Scores

| Category | Score |
|---|---|
| Content & Presentation | 16 / 25 |
| GitHub Collaboration | 15 / 25 |
| AI Evaluation Setup | 19 / 25 |
| Reflection Quality | 0 / 25 |
| **Total** | **50 / 100** |

Two things pull this total down: `reflection.md` is empty, and the video runs over the time limit. Both can be fixed. With a strong reflection, a cut under 3:00 and a finished README, this project could score in the mid-80s.

---

## How each score was given

### Content & Presentation: 16 / 25

- **Recency:** Strong. All four sources are from 2026: GitHub Octoverse (Oct 2026), Stack Overflow Developer Survey (Oct 2026), Veracode GenAI Code Security Report (2026) and Stanford "Canaries in the Coal Mine?" (Aug 2026 update).
- **Story:** The talk moves clearly from adoption to trust to security to jobs. Slides 5–7 cover career and social impact, not just the technology.
- **Accuracy:**
  - The slide 7 figure (−11%, Nov 2022 to June 2026) matches the Stanford paper.
  - The slide calls it an "employment rate," but it is a drop in the number of people employed.
  - The figure covers all of the most AI-exposed jobs, not just software developers.
  - Slide 6 shows "44%" for vulnerable AI-generated code, but the group's own research notes give Veracode's range as 38–44%. Only the top of the range was used.
  - Slide 2 says agents build a "full app in minutes" and update a repo "without touching a line of code." No source supports either claim.
- **Time limit (the biggest deduction):** The video is **4:01**, which is about 61 seconds over the 3:00 maximum. It looks like the three raw recordings joined without trimming (61s + 63s + 117s).
  - Slide 7 is on screen from about 2:40 to 3:35, almost a minute, for one scripted sentence.
  - Slide 2 is on screen for about 30 seconds.
  - There are 11 pauses of 1.5 to 4.6 seconds each, adding up to about 30 seconds of silence.
- **Participation:** All three members present, each in their own segment. There's speech all the way through, with slides and voiceover only, which is acceptable.
- **Discussion question:** Strong. It's open-ended, it's about careers, and it follows directly from slide 7. However, it **never appears on screen**: the video ends on the Sources slide.
- **Visual polish:**
  - An "Activate Windows" watermark is visible from slide 6 to the end.
  - Slides 1–3 sit in a smaller box with black borders, while slides 4–9 fill the screen. This makes the change between speakers obvious.

### GitHub Collaboration: 15 / 25

- **What works:**
  - Feature branches were used (`presentation`, `chore/setup-folders`).
  - PRs were merged (#5, #6, #7, #10). PR #10 delivered the final deck.
  - The folder structure is sensible (`ai-evaluation/`, `research-notes/`, `presentation-materials/`).
- **Uneven commits:** Counting all commits, including merges:
  - StarChaserX: about 15.
  - matthew: 9.
  - Jackie: 4. Two of those are uploading a file and then deleting it, and one has the message "README.md," which doesn't describe the change.
- **Backwards merge:** PR #6 merged `main` *into* a feature branch.
- **Mostly web uploads:** Most work was committed straight to `main` through the web uploader, much of it on December 13.
- **README is incomplete:**
  - Key findings still say "(to be updated)."
  - There are no AI evaluation links.
  - The sources are bare URLs with no titles, and the Stack Overflow survey-results link is missing.
  - The YouTube link sits inside parentheses.
- **File hygiene:**
  - `GPTPrompts`, `ResearchSUM` and `SriptForPPT` have no file extensions, and "Sript" is a typo.
  - `media-assets/` is empty, and `code-demos.md` just says "N/A."
  - About 17 MB of raw video is committed straight into git.
- **Incomplete notes:** `research-notes/ResearchSUM` starts partway through the Stack Overflow section. The GitHub/Octoverse summary was never committed.

### AI Evaluation Setup: 19 / 25

- **What works:**
  - The prompt gives a clear grader persona, course context, the links and four named 25-point categories with specific criteria.
  - It asks the grader to say what it couldn't access instead of guessing, which is a mature choice.
- **What's missing:**
  - The categories have no point breakdown inside them. For example, nothing says how much the time limit is worth compared with accuracy.
  - There's no description of what a 25/25 looks like versus a 15/25.
  - The prompt file isn't markdown (`GPTPrompts` has no extension).
  - There's no place in the repo yet for the two AI responses.

### Reflection Quality: 0 / 25

`reflection.md` has been 0 bytes since it was created on Dec 8. Part A is reasonably waiting for the AI evaluations, but no other section, heading or draft is there either, so there's nothing to grade.

**What Part A should include:**
- Where the two AI graders agreed and disagreed.
- Which grader you think was more accurate, and why.
- What each one missed or couldn't access.
- Concrete examples from this project, such as the 38–44% vs "44%" choice, the time overrun, and the upload/delete commits.

---

## Three strengths

1. **Strong, recent sources with clear notes.** `SOURCES.md` lists the date, publisher and focus of each source. `ResearchSUM` records specific figures and nuances, such as entry-level jobs shrinking through slower hiring rather than mass layoffs.
2. **A coherent story about impact on careers and society.** Trust (slide 5), security (slide 6) and entry-level jobs (slide 7) build to a discussion question that fits an audience of intro programming students.
3. **Evidence of a real Git workflow and fair speaking parts.** There are feature branches and merged PRs, and the script hands off between speakers ("Thanks, Matthew. I'm Zidian," "Hi, I'm Jackie"). Each member recorded their own segment.

## Three areas for improvement (highest impact first)

1. **Write `reflection.md` (25 points at stake).** Add headings for every part now, and fill in everything that doesn't depend on the AI feedback. Then write Part A with a direct comparison of the two evaluations.
2. **Cut the video to 2:30–3:00 and polish it.**
   - Cut every silence over about 1 second. That saves about 25 seconds.
   - Cut slide 7 down to its one scripted sentence. That saves about 35 seconds.
   - Show the Sources slide briefly without reading it aloud.
   - End on a slide that shows the discussion question.
   - Export the deck to video from PowerPoint (File → Export → Create a Video) to remove the watermark and make the slide size consistent.
   - While editing, fix the content issues: show Veracode as "38–44%," change "employment rate" to "employment," and source or soften the claims on slide 2.
3. **Finish the README and show more collaboration process.**
   - README: fill in key findings, add both AI evaluation links, and give full source titles.
   - Process: open Issues assigned to each member, link them from PRs, and start a Discussions thread with your question.
   - Contributions: get a content commit from Jackie, and use descriptive commit messages.
   - Files: rename them with proper extensions, and remove or fill the empty folders.

---

## Limitations of this evaluation

- **YouTube link:** It couldn't be opened, because both tries were redirected to a Google block page. I reviewed the video file the group provided and assumed it matches the YouTube upload. I couldn't confirm that the YouTube video is public or the same length.
- **Audio:** I couldn't listen to it. I measured sound levels to confirm continuous speech in three segments, but I couldn't confirm the voices are real people or that they follow the script word for word.
- **Issues, PRs, Discussions and contributors:** API access to these was blocked. The collaboration findings come from a git clone only: commits, branches and merge messages. Since PRs are numbered up to #10, Issues may exist that I couldn't see.
- **Fact-checking:** I checked only the Stanford source against the original. I didn't independently verify the Octoverse, Stack Overflow or Veracode figures.
- **Snapshot:** The repo was reviewed at commit `c3953db` (December 14, 2026). Later changes aren't reflected.
