---
"opencode-skills": minor
---

`code-review` now asks its open questions with the `question` tool before it reports, instead of leaving them under "Questions for the author" in the review. Answers are folded back into the findings, and only questions that are still unanswered appear in the report's **Open questions** list. Dismissing the form leaves every question open and the review carries on. A new no-ask mode skips the `question` tool and lists the questions in the report instead. The review uses it when the caller asks for it, when the tool is unavailable, or when the session is non-interactive. `implement-spec` runs its closing review in no-ask mode and lists the open questions in its final report, and `implement` notes that its review may ask questions.
