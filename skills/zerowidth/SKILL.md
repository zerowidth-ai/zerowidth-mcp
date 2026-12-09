---
name: zerowidth
description: Use when a choice is being weighed or has just been agreed in the conversation. Checks what the team decided before in ZeroWidth and how it went, and records the new decision with why, the goal, the number that should move and when to judge it.
---

# Keeping the team's record with ZeroWidth

ZeroWidth is the team's record of its decisions and how they turned out. While you work, two tools matter most: `recall` before a choice, and `report_decision` after one.

## Before a choice: check the record

- Call `recall` when the person is weighing options, or is about to do something that closes off other options: picking a tool or vendor, changing a price, dropping a feature, changing who owns something, setting a date.
- Put the question in one sentence.
- If the record has something that bears on it, say what the team decided before and how it went, and ask whether that still holds. If it has nothing, go on without mentioning it.
- Don't call `recall` for small choices inside the task, such as names and formatting.
- Call `context` instead of `recall` when starting real work on a feature, a system or a change. It gives the earlier decisions and how they went, who owns the topics involved, what they connect to, and what is still open, in one call.

## After a choice: record it

- Call `report_decision` once the person has agreed to a choice that changes what people will do or see. Report it in the same turn as the agreement.
- Report what the person said, even with no goal, number or date. Don't ask them to fill those in: ZeroWidth works out what it can, and the reply says what it did.
- Then tell the person in one line what you recorded, so they can correct it.
- Report each decision once. The reply gives the decision's id. If the person later says what it should change, a number or a date, call `report_decision` with that `id` and only what they added. Never report the whole decision again.
- If the reply says the decision looks like an earlier one, tell the person in a few words that it resembles that one, and don't report it again.

## What a good report holds

- **The choice**, in one plain sentence (`summary`), and the person's own words (`words`).
- **Why**: the reason the person gave (`why`). If they gave none, leave it out.
- **Who decided** (`decided_by`): when someone else made the call, name them. When the person you're working with decided, leave it out. The reply says who was recorded: if that is wrong, tell the person.
- **The goal** (`goal`): what should be different because of the choice.
- **The number** (`metric`) and which way it should go (`direction`, up or down), if the person named one. Use the name of a number the record already has; the reply lists some. A name the record doesn't have is added to the goal's text as "(number: …)", or becomes the goal if there is none, and the decision can't be judged until someone links a number. Don't invent a number.
- **When to judge it** (`judge_by`), in the person's words: a date such as 2026-12-15, or "in 30 days", "next week", "by Friday", "end of month" or "Q1". The reply shows the date it was read as. Anything it can't read, such as "after the March launch", is kept in the goal's text as "(judge by: …)", and ZeroWidth sets the date.
- **How they'll know** (`signals`), only if the person says what they'd see if it worked ("they ask for a proposal"): their words, who'd know, when. Never a feeling; never invented: with none, ZeroWidth suggests one.

## When something is missing

- Never invent a reason, a goal or a number the person didn't say.
- If the choice is clear but the goal, the number or the date is missing, report it as it is. Don't ask the person to fill them in.
- The reply asks something only when a number's name could mean two numbers, or when the decision may replace an earlier one. Pass those on to the person; don't answer them yourself.

## When not to report

- Nobody has agreed yet ("maybe we should", "what if we", "I'm thinking").
- A small choice inside the work that you made yourself: a name, a library, a layout.
- A question, a plan the person hasn't agreed to, or a summary of the conversation.
- The later steps of a plan: report only the step the person agreed to now, never the steps after it.
- A decision already in the record. Check with `recall` first.
- Anything the person said to keep private or off the record.

## Examples

`examples.md` has the report to make for each case.
