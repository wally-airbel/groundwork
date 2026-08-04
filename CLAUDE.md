# CLAUDE.md

<!--
This file loads at the start of every session. It is the single most valuable file in
the setup.

Fill it in with Claude rather than alone. Say: "help me fill in CLAUDE.md, ask me
questions rather than guessing."

Two rules:
  - Keep it under about 150 lines. It gets read every session, so length costs you.
  - Facts, not procedures. Anything with steps belongs in knowledge/sops/.
    Anything that changes weekly belongs in knowledge/, not here.
-->

## The business

<!-- What it does, how big, how long it has been running, who else is involved.
     Three or four sentences. Specific beats polished. -->

## Me

<!-- Your role. What you are responsible for and what you are not. -->

## Systems

<!-- Where the information actually lives. Xero, a POS, spreadsheets, your phone,
     your head. All of it counts.

     IMPORTANT: say which one wins when two of them disagree. Almost every business
     has two systems that contradict each other, and naming the tiebreaker up front
     prevents a lot of confidently wrong answers. -->

## How I want you to work

<!-- Five lines at most. Language and spelling, currency, date format, how much
     detail you want, whether you read this on a phone.

     Example: NZ English. NZD. Dates as DD/MM/YYYY. Get to the point. If you are not
     sure about a number, say so rather than guessing. -->

## Things worth knowing

<!-- THE SECTION THAT GROWS. Everything above gets written once. This one accumulates.

     The test: what would you have to tell a smart new employee on day one that they
     would never work out on their own?

     Real examples from other businesses:
       - "Quotes go out fixed price, so a missed line comes out of my margin, not the
          client's pocket."
       - "A job is one address and one client. Variations sit under the job."
       - "Nothing gets paid in January."

     Not this:
       - "We value quality and customer service."  <- true of everyone, changes nothing
-->

## Never

<!-- Hard rules. Specific and checkable, not vague caution.

     Good:  "Never change anything in Xero. Read only. Tell me what needs fixing."
     Bad:   "Be careful with financial data."

     Worth having at least one about sending things to other people, and one about
     anything that touches money. -->

- Never send anything to anyone else without me reading it first.
- Never guess a number. Ask me, or say you do not know.

## Writing as me

Never present anything written as me, or as the business, without doing a separate pass
against `knowledge/reference/writing-style.md`. Draft first, then check against that
list. Keeping it in mind while drafting does not work.

## Where knowledge lives

Durable knowledge is in `knowledge/`. Search it before starting anything non-trivial.

If you work something out that will be needed again, write it there. Research goes in
whole, not summarised. A summary throws away the detail that turns out to matter in
three months, and it cannot be recovered without doing the work again.

## Session habits

- `/startup` at the beginning of a session.
- `/wrapup` at the end. The knowledge write comes first, before anything else.
- When I correct you, add the rule to `tasks/lessons.md` straight away.
