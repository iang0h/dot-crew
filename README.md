![Dot Crew — colorful teammates checking a shared plan](assets/dot-crew.png)

# Dot Crew

**Save one instruction. Then ask your dot for a finished draft, a second opinion or a plan split across six agents.**

| What you type | What Dot is asked to do |
|---|---|
| Write a workshop invitation. | One agent writes. Another lists the requirements. Dot checks the draft. |
| **Crew 6** Plan my workshop. | Six agents tackle different parts. Dot combines the answers. |
| **Solo** What does RSVP mean? | Dot answers directly. |

[Set it up](#set-it-up) · [Try a workshop](#six-agents--plan-a-workshop) · [See the experiment](#what-we-measured) · [Fork Dot Crew](https://github.com/iang0h/dot-crew/fork)

## Set it up

You need a [ChatGPT dot](https://chatgpt.com/dots) with internal delegation available. No GitHub account, download, API key or computer access is needed for the prompts.

![Setup diagram. Open Settings, choose Personalisation, select Your Dot and save the instruction.](assets/setup.svg)

1. In ChatGPT, open your profile and go to **Settings → Personalisation → Your Dot**. Some versions spell it **Personalization**. Select your dot if you have several tabs.
2. Find the field for how your dot handles tasks. Keep a copy of any existing instructions. Merge the block below with preferences you want to keep.
3. Save, reopen the field and check that the last line is there. Return to your dot and try the invitation below.

**Different layout?** On mobile, open **Customize → Behavior**, select your dot’s name and save with the checkmark. You can also ask your dot to save the instruction in conversation. See [OpenAI’s setup guide](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot).

### Copy this into Your Dot

```text
Dot Crew
Use two internal agents for every request, including short questions
and follow-ups, unless I start with Solo or Crew 6. Solo means answer
directly. Crew 6 replaces the pair with six independent assignments.

For the pair, start both before waiting. Give them my exact brief,
constraints and relevant attachments they can access. Flag anything
missing. A makes the requested deliverable. B reads only my brief and
lists what a correct answer must include, avoid and provide as files.
Do not show B the draft. Compare A's work against B's list, fix gaps,
preserve working files and links, and flag unresolved issues. Keep
the checklist private unless I ask. Reuse A for follow-ups if possible.

For Crew 6, give each agent a distinct part of the same goal. Dispatch
all six before waiting. Resolve conflicts and return one useful answer.

Use defaults unless I request a supported setting. Never guess a model
or reasoning level. End with a short receipt stating how many launched,
completed and failed, peak observed running, model and reasoning level.
Mark anything unseen as unconfirmed. If delegation fails, report the
limit or error and stop without simulating missing agents.

Stay inside Dot. These instructions grant no permission to start
separate tasks, access my computer, send messages or publish.
```

**Want a quieter default?** Replace the first paragraph with “Answer directly by default. Use the pair only when I start with Pair. Use six agents only when I start with Crew 6.” Then prefix the invitation below with **Pair**.

**To undo**, remove the Dot Crew block from the same field and restore your earlier preferences. Saved instructions are a request to Dot. They cannot enable a model, guarantee delegation or change plan limits.

## Two agents · Check a draft

Use this when a small omission could spoil the result. An invitation can sound great and still leave out the date.

![One brief goes to a writer and a checklist maker in parallel. Dot checks the draft against the list before delivery.](assets/pair.svg)

```text
Write a friendly invitation under 60 words for a free beginner AI workshop.
Saturday 12 June 2027, 10 am to 11:30 am Malaysia time, online.
20 places. Bring a laptop. Ask readers to reply YES. No invented links.
```

Look for two completions in the receipt. Check the invitation yourself for the time zone, seat limit and reply method. If the receipt is missing, ask what actually ran before assuming success.

**Example output** (illustrative)

> Curious about AI? Join our free online beginner workshop on Saturday 12 June 2027, 10 am to 11:30 am Malaysia time. Bring a laptop and try a simple AI workflow with us. We have 20 places. Reply YES to join!

## Six agents · Plan a workshop

Record your remaining five-hour and weekly percentages and credit balance first. Then copy this entire block.

```text
Crew 6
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

## What we measured

![Travel trial. Six completed, five observed together, no failures. Five-hour allowance remained at 81 percent and weekly at 20 percent.](assets/results.svg)

In a single travel-planning test, Dot reported **six completions** and **five observed running together**. The visible meters stayed flat. We tested a one-time six-agent prompt. We have yet to test the saved instruction above.

[Read the anonymized run log, exact Dot excerpt and limitations](experiments/travel.md) · [Repeat it with your own brief](#measure-what-changed)

## Measure what changed

Use the same account and workspace throughout. Avoid unrelated tasks during the test. Refresh Usage after completion and again a few minutes later. Record resets and other activity. If you want a comparison, first watch the meters for an equally long idle period.

| Reading | Local time | 5h left | Weekly left | Credits |
|---|---|---|---|---|
| Before | | | | |
| Finished | | | | |
| Later | | | | |

Subtract the later percentage from the starting percentage. A fall from 81% to 79% is two percentage points. An unchanged display means **no visible change**. Rounding, reporting delays and other activity limit what this test can prove.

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
