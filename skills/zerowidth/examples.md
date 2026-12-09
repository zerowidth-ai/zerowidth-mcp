# Examples

What to do, and why. The reports are written the way the person would say them, with nothing added.

## Report

Person: "OK, a shared inbox, not personal email. Each customer needs one place to write to and we'd be forwarding messages by hand. Answering a customer should take minutes, not a day. Let's check the average reply time in a month."

Two real options, one chosen, with a reason, a goal, a number and a time, all said by the person.

```
report_decision
  summary: Use a shared inbox instead of personal email.
  why: Each customer needs one place to write to, and we'd be forwarding messages by hand.
  goal: Answering a customer takes minutes, not a day.
  metric: average reply time
  direction: down
  judge_by: in 1 month
  words: OK, a shared inbox, not personal email. Each customer needs one place to write to and we'd be forwarding messages by hand. Answering a customer should take minutes, not a day. Let's check the average reply time in a month.
```

## Report

Person: "We won't offer a free plan this quarter. Let's see what trials do first."

A choice not to do something still changes what people see. The person gave a reason and no goal, number or date, so none is written.

```
report_decision
  summary: No free plan this quarter.
  why: See what trials do first.
  words: We won't offer a free plan this quarter. Let's see what trials do first.
```

## Report

Person: "Ship it Friday."

A clear agreement with a date. No reason was given, so none is written.

```
report_decision
  summary: Ship it on Friday.
  words: Ship it Friday.
```

## Report

Person: "Priya said we're going with the annual price. I'm fine with that."

The person agrees to a decision someone else made. The record should name who made it.

```
report_decision
  summary: Go with the annual price.
  decided_by: Priya
  words: Priya said we're going with the annual price. I'm fine with that.
```

## Look it up

Person: "Should we move the launch to March? What do you think?"

A choice is being weighed and nothing is agreed. Check what the team decided about launch dates before.

## Don't report

Person: "Maybe we should drop the weekly email. Let me think about it."

Nobody has agreed. Wait for the agreement, then report it.

## Don't report

You picked a function name, or a library for a date calculation, while doing the task.

A small choice inside the work. Nobody will do or see anything different because of it.

## Report

Person: "Here's the plan: move billing, then retire the old admin, then email everyone." Then: "OK, do the billing move first."

Report the step that was agreed, not the whole plan.

```
report_decision
  summary: Move billing first.
  words: OK, do the billing move first.
```

## Don't report

Person: "Let's keep the weekly standup on Tuesdays." `recall` shows the team decided that last month and nothing has changed since.

Already decided, and the record has it. Tell the person it is already there, and report only if they are changing it.

## Report

Person: "Go with the cheaper vendor." Nothing about why, what it should change or when to check.

The choice is clear. Report what was said and nothing more; don't ask for a goal or a date. The reply says what ZeroWidth did about what is missing.

```
report_decision
  summary: Go with the cheaper vendor.
```
