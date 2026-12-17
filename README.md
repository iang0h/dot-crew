![Dot Crew — colorful teammates checking a shared plan](assets/dot-crew.png)

# Dot Crew

**One prompt, two ways to work with your ChatGPT dot.** Get a draft checked against your brief or split a bigger project into six parts.

Open [ChatGPT Dots](https://chatgpt.com/dots), choose your dot and paste either example. Both work as written. Swap in your own details when you're ready. You need a dot that supports internal agents. No installation, API key or Mac access is needed for these prompts.

[Try two agents](#two-agents--check-a-draft) · [Try six agents](#six-agents--plan-a-workshop) · [Check usage](#measure-what-changed) · [Optional Codex skill](#optional-codex-skill)

## Two agents · Check a draft

Use this when a small omission could spoil the result. An invitation can sound great and still leave out the date.

![One brief goes to a writer and a checklist maker in parallel. Dot checks the draft against the list before delivery.](assets/pair.svg)

```text
Write a friendly invitation under 60 words for a free beginner AI workshop.
Saturday 12 June 2027, 10 am to 11:30 am Malaysia time, online.
20 places. Bring a laptop. Ask readers to reply YES. No invented links.

For this request, launch two internal Dot agents in parallel with
default settings. Give both the brief above, including every constraint.
A writes the invitation. B independently lists what it must include
and what to avoid, without seeing A’s draft.

When both finish, compare A’s draft with B’s checklist. Fix omissions,
check the word count and return the final invitation plus a short
check note. Flag missing facts instead of guessing. Do not send it.
Stay within Dot. If delegation fails, say what ran and stop.
```

**Example output** (illustrative)

> Curious about AI? Join our free online beginner workshop on Saturday 12 June 2027, 10 am to 11:30 am Malaysia time. Bring a laptop and try a simple AI workflow with us. We have 20 places. Reply YES to join!

**Why the last step matters.** The checklist only helps if someone uses it. Dot compares the two answers before you see the result. For a quick question, just ask normally.

<details>
<summary>Reuse this with a short trigger</summary>

Paste this once in the conversation where you want to use it. Start a later request with **Pair:** to activate it. A new conversation may need the instruction again.

```text
In this conversation, when I begin a request with “Pair:”, ask two
internal Dot agents to work in parallel. A prepares the deliverable.
B independently extracts requirements and constraints from my brief.
Pass along all relevant instructions and only the materials needed.
Compare A against B, fix gaps and return the result with a short note
about anything unresolved. Keep the same A for follow-ups if available.
Use defaults. If I specify a model or reasoning setting, report only
what you can verify. Mark unknown settings unconfirmed. If delegation
fails, explain and stop. Keep this read-only inside Dot. For other
messages, respond normally.
```

</details>

## Six agents · Plan a workshop

Record your remaining five-hour and weekly percentages and credit balance first. Then copy this entire block.

```text
We have RM500 and 90 minutes to teach 20 beginners how to build their
first AI workflow. The room and Wi-Fi are free. Everyone brings a laptop.

Launch six internal Dot subagents with default settings. Dispatch all
six before waiting. Give each the whole brief and one assignment.
1. Design an agenda that totals 90 minutes.
2. Design a hands-on exercise using fictional customer feedback.
3. Allocate the RM500 budget and label estimated prices.
4. Plan for login problems, weak Wi-Fi and accessibility needs.
5. Draft a 60-word invitation with no unconfirmed promises.
6. Define a practical success test and a three-question exit survey.

Work only inside Dot. No separate ChatGPT or Codex tasks, local access,
purchases, messages or publishing. If delegation is unavailable, stop
and explain. If capped, report the actual count without retrying.
Give me one coherent workshop plan, resolve timing and budget conflicts
and flag assumptions. Include launched, completed, failed, peak observed
running, and model if visible. Mark anything unobserved as unknown.
```

For your own project, change the brief and six assignments. Give each agent enough context to start immediately. Let Dot combine their findings after they finish.

## Measure what changed

Use the same account and workspace throughout. Avoid unrelated tasks during the test. Refresh Usage after completion and again a few minutes later. Record resets and other activity. If you want a comparison, first watch the meters for an equally long idle period.

| Reading | Local time | 5h left | Weekly left | Credits |
|---|---|---|---|---|
| Before | | | | |
| Finished | | | | |
| Later | | | | |

Subtract the later percentage from the starting percentage. A fall from 81% to 79% is two percentage points. An unchanged display means **no visible change**. Rounding, reporting delays and other activity limit what this test can prove.

In one travel-planning trial, Dot reported six completions and observed five running together. Both displayed percentages stayed unchanged. The model and six-way overlap were unconfirmed. This workflow offers no guarantee of unlimited use or access to a particular model.

[OpenAI’s usage guide](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits) distinguishes Dot’s own work from separate ChatGPT or Codex tasks that consume shared allowance. Check [Dot availability](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) for your account.

## Optional Codex skill

Download this repository using **Code → Download ZIP**, extract it and copy the entire [dot-crew folder](skills/dot-crew/) into your project's `.agents/skills/` directory. Start a new Codex session there and try:

```text
$dot-crew Prepare a Dot prompt for comparing three venues for a 20-person
workshop. Include a blank quota log. Prepare only.
```

The skill prepares the prompt and interprets readings. It does not connect accounts. Running Codex itself can use quota, so prepare the prompt before taking your baseline and paste it directly into Dot.

Share only anonymized results with the community. Keep private links, account screenshots and credentials out of public issues.

## Share a prompt

Star the repo to find it again. [Fork Dot Crew](https://github.com/iang0h/dot-crew/fork) to add your own example. Include a fictional brief, the exact prompt and one way to tell whether the output succeeded.
