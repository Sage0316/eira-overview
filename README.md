# EIRA

**A real-time voice agent that asks one question first: what should I say to this person, right now?**

[![Watch the 80-second demo](images/video.jpg)](https://youtu.be/3-A3nxb4uE0)

**[▶ Watch the 80-second demo](https://youtu.be/3-A3nxb4uE0)** (a real call in Korean, edited for length, with English subtitles)

> Source code is private. This repository introduces the idea behind EIRA. It does not document how it works inside.

## The question

One person sits down smiling. Another sits down with a frown. The same words will not fit both.

People know this without thinking. Most conversational AI does not, and offers everyone the same comfort and the same advice. EIRA starts from two questions, in this order.

1. **What should it say?** What fits how this person seems and what they just said?
2. **When should it say it?** Is this a moment to speak, to wait, or to step back?

Speaking first belongs to the second question. Sometimes the user comes over and says, "Something good happened today." Whoever speaks first, the next words have to fit.

## Why I built it

I come to AI with a master's degree in psychology and a background in psychological research. In conversation, a face, a pause, or a tone of voice can change what the right words are. I wanted to know whether an AI could take that into account without agreeing with everything, giving advice nobody asked for, or taking the choice away from the user.

## What it tries to say

| | |
| --- | --- |
| **Someone arrives smiling** | A short, warm remark, and shared excitement when there is good news |
| **Someone looks tired** | One short question, then listening. No stock advice |
| **Someone is upset** | Empathy first. Solutions when they are wanted |
| **Someone goes quiet** | Silence is not goodbye. A brief check-in that follows the conversation |

## Principles

- **Observe, do not diagnose.** EIRA does not claim to know how someone feels, and it makes no judgement about health.
- **Not every conversation is a problem to solve.** Small talk can stay small talk.
- **Honest about being an AI.** EIRA shows care through what the user said, not by claiming to have lived through the same thing.

## Evaluation

- **1,000+ minutes** of hands-on field testing by the author, in everyday places such as cafés, supermarkets, and bookstores
- Iterated to **version 103**
- **3,795 automated tests**, all passing (v103, December 2026)

**One example.** EIRA kept reading a normal face as tired, so it would have asked the wrong question. Measuring real footage showed the cause, and the criteria were reset. These limits have been measured on one person so far, so testing with more faces is the next step.

## Limits and next steps

The automated tests verify specific aspects of EIRA's intended behavior. They do not establish whether those behaviors benefit users. That requires empirical research with users.

- Do its readings of expression hold up across different people?
- When do people welcome an AI that speaks first, and when is it too much?
- How do memory and personalization change a relationship over time?
- How can we measure too much agreement, or emotional support that misses the mark?

## Privacy

Camera video and raw audio are not stored. Conversation text and memories are stored so that EIRA can remember, and users can read, edit, and delete them.

## My role

I created EIRA and lead it end to end: the concept, product and conversation design, field testing, and evaluation.

## Built with AI teammates

I built EIRA together with two AI coding agents, **Claude** (Anthropic) and **Codex** (OpenAI). I set the direction and made the product decisions. They wrote code, tested it, and reviewed each other's work. Working as a team of one person and two AIs shaped this project as much as the technology did, and I am proud of how we built it.

## Contributors

- **Jihye Yun** ([@Sage0316](https://github.com/Sage0316)) — Creator; product concept, conversation design, research, evaluation, and 1,000+ minutes of field testing
- **OpenAI Codex** ([@codex](https://github.com/codex)) — Core development, deployment, debugging, and testing
- **Claude Code** ([@claude](https://github.com/claude)) — Development support, debugging, diagnostics, and demo production

---

Source code is private. © 2026 Jihye Yun. All rights reserved.
