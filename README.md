# Debate Coach Skill for Claude

A skill for Claude (Cowork / Claude Code) that turns Claude into a rigorous intellectual sparring partner. Give it a topic and a position — or drop in an essay — and it will challenge your thinking, expose weaknesses in your argument, and push you to sharpen your reasoning through Socratic questioning and direct counterarguments.

## What it does

Rather than validating your ideas, the Debate Coach pushes back. It opens with probing questions to understand *why* you hold your position, then works through your argument's vulnerabilities one at a time — asking questions that make you do the thinking, then following up with evidence and challenges when needed. The goal isn't to beat you; it's to help you leave the conversation with a stronger, more defensible argument than you arrived with.

**Two modes:**

- **Conversational** — State your topic and position directly, and debate back and forth in real time. The skill adapts to your responses, presses harder where you're weak, and grants ground where you're strong.
- **Document** — Paste in an essay, article, or written argument and get a structured critique: what's working, what's vulnerable, what assumptions need defending, and what a sharp critic would say.

## Example interactions

**Conversational mode:**
> "I want to debate. My topic is remote work. My position: companies should allow fully remote work permanently — it increases productivity and there's no good reason to require people in the office."

**Document mode:**
> "I wrote this argument and want you to stress-test it: [paste essay or article]"

## How it works

1. **Intake** — Claude gets your topic and position (or reads your document). If your position is vague, it asks you to sharpen it before proceeding.
2. **Probing questions first** — Before launching counterarguments, Claude asks one or two questions about your reasoning: "What's the strongest reason you hold this view?" or "What would change your mind?" This surfaces your assumptions early.
3. **Question-led challenges** — Instead of just telling you where you're wrong, Claude asks the question that would expose the weakness. If you can't answer it, then it brings in the evidence and explains why it matters.
4. **Back-and-forth** — The rhythm is conversational: one challenge at a time, building on your responses, noting when you've shifted positions or created contradictions.
5. **Synthesis** — When you're done, Claude summarizes what you defended well, the strongest remaining challenge to your position, and what you should think harder about.

## Installation

1. Download `debate.skill`
2. Double-click to install in Cowork
3. In your next session, try: *"I want to debate with you about X. My position is..."*

## Tips for getting the most out of it

- **Be specific up front.** The more clearly you state your position, the sharper the pushback will be. "Social media is bad" is harder to debate productively than "Social media has made teenagers measurably worse off and the net harms outweigh the benefits."
- **Don't concede too fast.** If Claude challenges something, try to actually defend it before giving it up. The best thinking happens when you're forced to articulate your response.
- **Use it for writing prep.** Paste in a draft essay or argument and ask for a stress-test before you publish or present it.
- **Ask for a synthesis at the end.** When you feel like you've covered the ground, ask "What's the strongest thing still working against my position?" to get a clean summary of where you stand.

## Built with

[Claude](https://claude.ai) · [Cowork](https://claude.ai) · [Claude Agent SDK](https://docs.anthropic.com)
