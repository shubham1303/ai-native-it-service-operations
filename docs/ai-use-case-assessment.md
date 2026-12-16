# AI use-case assessment: helpdesk resolution time

This is a one-page summary. The decision was made in Milestone 4 (2026-09-11), and the full evidence is in [problem-validation.md](problem-validation.md).

## In one paragraph

I took a real helpdesk export, 17,263 external-support tickets from 2019 to March 2023, and asked whether AI should be used to cut resolution time. Before comparing AI with anything else, I required the problem itself to be proven: a delay that keeps happening, that someone could control, and that actually hurts. The data showed clearly where the time piles up. It didn't show that any of that time was avoidable. So I didn't recommend AI, and I didn't recommend rules or a process redesign either. My answer is "not yet", together with a written list of the evidence that would change it.

## The question

Should this helpdesk use AI to reduce time to resolution? Median recorded resolution is 6.09 days, but the mean is 21.39 and p90 is 54.08. A long tail like that is exactly what attracts an AI pitch, whether a triage bot, automatic reminders or a ticket summarizer.

## The two gates

I split the decision into two gates, and the second one couldn't open until the first had passed:

1. **Is there a problem worth fixing?** It has to recur, be controllable and cause real harm, measured on a defined population.
2. **Which fix?** Compare AI against process redesign, routing rules, better forms, deterministic automation, knowledge management and dashboards. AI has to beat the simplest option that would do the job.

## What the data showed

- **Waiting is where the time goes.** It takes 42% of observed status time. The 7.6% of tickets (1,299) that enter Waiting more than once account for 25% of all waiting time.
- **But Waiting is one status covering very different things.** The 32 episodes I reviewed included customers sending the wrong logs, UAT and approvals, DNS and access problems, engineers investigating, scheduled releases, and tickets closed after no reply. One 65-day wait moved from access problems to business testing to closure for no reply.
- **Long waits didn't lead to worse recorded outcomes.** Within 30 days, 2.13% of tickets reopened after a long first wait, against 2.41% after a short one. Validation returns were 1.44% against 2.99%.
- **None of the reviewed episodes met the standard for "avoidable".** The export doesn't record when a ticket became ready to act on, who could act, what response time was expected, or what harm the delay caused.
- **The runner-up candidate didn't hold up either.** The 827 "validation returns" aren't a reliable rework signal, because the same transition also appears after testing succeeded.

A limit on the review: an LLM did the first pass on each episode, I kept the source references for every judgment, and nobody from the actual helpdesk has checked them.

## Decision

**Gate 1 not passed, so no AI.** I'm not recommending a non-AI fix either. Building a rules engine for an unproven problem is the same mistake as building a chatbot for one. The baseline stands as a measurement, and the problem becomes a question to answer: *when diagnostic information or a dependency is ready, does a controllable coordination failure delay a feasible next action and cause a meaningful adverse outcome?*

## If the gate opened: how I'd screen the options

The narrowest lead is customers sending wrong or incomplete diagnostic information. In case 1007739, for example, the logs came from the wrong directory and dates, and then hit file-size and extraction problems. If that problem were validated, I'd work up from the simplest option and stop at the first one that's enough.

This is a screen I'd run, not one I have run.

| Option | What it would do | Evidence needed before choosing it |
|---|---|---|
| 1. Standard diagnostic request (SOP / template) | Tells the customer exactly which logs, dates and size limits to send | How often diagnostics come back wrong or incomplete in a representative sample; whether "the right logs" can be specified in advance |
| 2. Structured intake and upload checks | Required fields, plus date-range and file-size checks at upload | That the failures can be caught by rules (wrong dates, file too large) rather than needing judgment |
| 3. Ready-to-act alert | Notifies the owner when the customer's material arrives | Ready-to-act timestamps and owner availability; evidence that the gap after arrival is the slow part |
| 4. AI assistant, with a human sending | Reads the ticket and the customer's reply, drafts a specific diagnostic request, or flags whether what arrived answers the question | Options 1–3 still leave a meaningful gap; labeled examples of sufficient and insufficient exchanges; beats the template on held-out tickets; a human-review policy |

Even then, this dataset couldn't evaluate option 4. Text exists for only 340 primary tickets, all from 2022 and skewed toward difficult cases. Masking also strips out the logs and technical detail an assistant would need in order to judge anything.

## What would change the answer

- A dated record of when prerequisites were complete and the ticket was ready to act on
- An accountable owner, with the authority to act and the availability to do it
- A response expectation confirmed by the process owner
- Complete communications, including those that happened off the platform
- Independently measured harm: restoration, user impact, missed commitments
- Process owners judging a consecutive or random sample, not a hand-picked one

With that evidence, gate 1 could pass for the diagnostic lead, and the screen above would run for real.

## Why stopping here is the result

Building on an unproven problem gives you a demo that can never show impact. The useful output of this assessment is two things: a measured baseline, and a precise statement of what the business would have to show before any fix, AI or not, is worth funding.
