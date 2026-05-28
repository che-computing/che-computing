# Conversations

## Key idea

A chat is at its best when you treat it as a *conversation*, not a search bar. Multi-turn discussions, such as design tradeoffs, exploring an unfamiliar library, or talking through a problem that you can't quite articulate, are where conversational interactions are better compared to single-shot edits or fire-and-forget agents. The patterns in this section apply whether you are in a dedicated web chat or your editor's side panel; see [section 03](../03-in-editor-workflow/) for choosing between those venues. The skill is steering the conversation so it stays useful.

Another way to think about a chat with a capable model is as a kind of programming in natural language: you specify what you want, the model executes, you observe the output, and you refine the specification. The skills that make a programmer effective, including clarity, decomposition, anticipating ambiguity, and iterating, turn out to be the same skills that make a chat user effective. Until LLMs, natural language was almost never an executable specification, and this is one of the more remarkable shifts the technology has produced. This shift explains why "prompt engineering" became a buzzword. It's not magic words or incantations, it's specification quality. The same reason a vague programming spec produces buggy code, a vague prompt produces vague output.

## Key goals

- Recognize the kinds of problem that benefit from a multi-turn chat
- Open conversations in a way that sets them up for success
- Manage context across turns so the model stays grounded
- Know when to start a fresh chat versus continuing the current one
- Know when to end the conversation and just write the code

---

## When a conversation is the right tool

The mode chart in [section 01](../01-three-modes/) tells you to reach for chat when the answer is words, not code-in-place. Within that bucket, multi-turn conversation is specifically valuable for:

- **Design tradeoffs.** *"I'm choosing between approach A and B. What should I weigh?"* The model can lay out the dimensions and you can push back on weightings.
- **Exploration of unfamiliar territory.** *"I've never used asyncio in Python. Walk me through what the event loop is actually doing."* Each follow-up question sharpens the model's answer.
- **Talking through a problem you can't quite name.** *"Something feels wrong about this architecture but I can't put my finger on it. Here's the structure..."* The act of describing it often clarifies your own thinking, and the model's questions back can probe weak spots.
- **Learning a new domain or library.** Conversations let you ask the dumb questions you'd be embarrassed to ask a colleague repeatedly.

If you find yourself wanting the model to *produce a specific edit*, you have drifted out of conversation territory. Switch to the editor or an agent.


## Opening well

A useful prompt pattern is to open with three things:

1. **What you're trying to do** (the goal, in one sentence)
2. **What you've considered or tried** (the relevant constraints and prior work)
3. **The specific question** (one question, not five)

Compare:

> "Should I use asyncio or threads?"

against:

> "I'm building a CLI tool that scrapes data from ~50 HTTP endpoints and writes them to disk. The endpoints are slow (1–3 seconds each) but the work per response is light. I'm choosing between `asyncio` with `aiohttp` and a `ThreadPoolExecutor`. Given that profile, which would you reach for, and why?"

The first prompt gets you a generic comparison. The second gets you a specific recommendation grounded in your problem.


## Managing context across turns

Chat models do not have memory of your project. Instead, they have memory of *this conversation*, and that memory is bounded by the model's **context window** — the amount of recent conversation it can attend to at once. Current chat services handle tens to hundreds of thousands of tokens per session, but once a chat exceeds the limit the interface usually truncates or summarizes the oldest turns silently, and even within the limit the model attends more reliably to recent content than to material from many turns ago. The three strategies below work because they keep the most relevant material at the recent end of the window where the model can still see it clearly. As the conversation grows, three things matter:

### Re-paste changed code rather than referring to "the function I sent earlier"

If you've edited code based on the model's suggestion and want to continue the discussion, paste the *new* version. Saying "I tried your suggestion, but..." without showing what you actually did leaves the model guessing whether you implemented its suggestion correctly.

### Summarize your own thinking back to the model occasionally

Especially in longer conversations, a short *"so what I'm taking away is X, Y, Z — am I missing something?"* anchors the conversation and surfaces misunderstandings cheaply. It also forces you to articulate what you've learned, which is half the point.

### Watch for the model drifting

If the model starts repeating itself, hedging more than answering, or generating increasingly generic advice, it has likely run out of useful things to say with the context it has. That is a signal to either (a) introduce new information (code, constraints, examples) or (b) end or clear the conversation.


## When to start fresh

Conversations accumulate context that can both help and hurt. Start a new chat when:

- **You've shifted topics.** The new question has nothing to do with the previous discussion. Old context will leak in.
- **The conversation went sideways early.** If the model misunderstood your first message and the next several turns were spent correcting course, the corrected understanding is buried under that wrong understanding. A fresh start with a better first message is often faster.
- **The chat has become long enough that important details from early turns are out of recent attention.** Most chat interfaces handle this gracefully, but very long chats can have the model "forget" something you said ten turns ago. Restating it in a fresh chat is sometimes easier than fighting it in the existing one.

There is no virtue in keeping a chat going longer than it needs to. Open a new one freely. Conversations are cheap. When you're deciding "should I keep this conversation going or start fresh?" you should be biased toward starting fresh.


## Patterns that work

- **Compare and contrast.** *"What are the practical differences between pandas `merge` and `join`? When would I reach for each?"* Models are good at structured comparisons.
- **Devil's advocate.** *"I'm planning to use approach X. What would make that a bad choice? What's the strongest argument against it?"* Inverts the default "let me help you do what you said" tendency.
- **Explain to a target audience.** *"Explain CRDTs to me as if I have 10 years of backend experience but no distributed-systems background."* The audience framing tightens the level of abstraction.
- **Critique my draft.** *"Here is my approach / commit message / README. What's confusing or weak?"* Models are surprisingly useful as a first-pass reviewer.
- **Walk me through.** *"Walk me through what happens when I call `requests.get(...)`. Don't skip the boring parts."* Good for building mental models of libraries you use but don't fully understand.
- **Iterate on the prompt itself.** *"What would I have to add to my question to get a better answer?"* or *"Help me rewrite this prompt to be more specific."* The model is often perceptive about its own failure modes, and the resulting prompt is sharper than what you started with. Especially valuable when you are crafting a prompt you will reuse — a template, a system prompt, or an agent's instruction.

## Patterns that don't

- **Asking for "the best" with no criteria.** *"What's the best Python plotting library?"* gets you a generic matplotlib-vs-seaborn-vs-plotly survey. Add criteria like *"for publication-quality figures with mathematical annotations, where I need fine control over axes and tick formatting"* and the answer becomes more useful.
- **Long preamble before the question.** Models read top-down, but the actual question is what they answer. If you bury it in paragraph three, the model may answer paragraph one.
- **Asking the model to "be honest."** It is already trying to be helpful. The frame that works better is "what's the case against," not "be honest about whether this is good."


## When to stop talking and write code

A conversation has done its job when you can clearly articulate the next concrete action. At that point, more conversation is procrastination, and the work should move to whichever execution mode fits — an inline edit for a single function, an agent to draft a multi-file change you will then review, or your own keyboard for the parts that benefit from your hands-on judgment. If you get stuck, come back to the conversation.

Watch for these stop signals:

- You catch yourself nodding along to the model's responses without learning anything new
- You've already decided what to do and are looking for permission
- The conversation is now about minor details that you could resolve by trying the thing

The point of the conversation was to get you *to* the work, not to replace it.


## Exercises

> **Exercise 1:** Open a chat about a real design decision you're currently facing. Use the three-part opening (goal, what you've considered, specific question). Note how the answer differs from a one-line version of the same question.

> **Exercise 2:** Take a conversation you had recently that felt unproductive. Reread it from the model's perspective: what context was missing? Was the question buried? Now imagine the version of the chat you'd have if you started over with what you know now.

> **Exercise 3:** Try the "devil's advocate" pattern on a decision you've already made and feel confident about. The discomfort of hearing the strongest argument against is informative — sometimes the decision survives intact (now better justified), sometimes it doesn't.
