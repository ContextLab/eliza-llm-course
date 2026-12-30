# Assignment 1: Building the ELIZA Chatbot

> **Getting your repository:** GitHub will email you an invitation to your own private repository ([details below](#getting-your-repository))
>
> **Due:** January 25, 2027 at 11:59 PM EST
>
> Do your work in the notebook that's already in your repository (I recommend using Google Colab), then save it back to your repository before the deadline.

---

## Overview

In this assignment you'll build a simplified version of ELIZA, one of the first chatbots. Joseph Weizenbaum created it at MIT between 1964 and 1966. ELIZA plays the part of a (Rogerian) psychotherapist, and it does this by matching patterns in what you type and rearranging your words. There's no learning involved.

Once your chatbot is working, you'll try to figure out why something so simple can feel like a conversation. You'll also compare it to a modern chatbot, and reflect on the "ELIZA effect" (i.e., our tendency to think that a computer program understands us like another person would).

I designed this to be about a week of work, and you'll have a bit longer than that to do it (January 13 to January 25).

### Vibe coding is encouraged!

For this assignment, it is *possible* to code everything from scratch in the time you have. However, I strongly recommend that you use a coding agent to help you implement the core components. Some suggestions are provided [below](#resources-and-references). If you're already familiar with vibe coding, then feel free to use whatever approach you're comfortable with. If you're new to vibe coding, or if you'd like to try something different, what works well for me is:

1. Start with a highly detailed description of *exactly* what you want your coding agent to make. I would suggest including the assignment as a reference file to provide additional instructions and context. But to increase the chances of getting *working* code (and to avoid hallucinations and other quality issues), you should explain as clearly as possible precisely what the core algorithms are, how the work should be approached, and so on. In order to create this document, it is critical that *you* have a detailed and comprehensive understanding of what the solution should look like. You don't necessarily need to know how to *code* it yourself (LLMs are fantastic at writing code), but you *do* need to know exactly what each function will do (i.e., what are the inputs, what are the outputs, and how can you convince yourself that it's working-- including tricky edge cases). It helps to include examples to illustrate how each component should work.

2. Next, pass your description to your coding agent, and ask it to come up with a detailed **technical design document**. You should review this in detail, edit carefully, and iterate (with help from the coding agent, other LLMs, web searches, and your own intuitions) until you are 100% happy with the design. Ideally the design should contain skeleton code and/or code snippets showing exactly how each component of your project will be implemented.

3. Once you have your technical design document, the next step is to construct a detailed **implementation plan**. Given your *target* (i.e., your technical design document) ask your coding agent to draft a plan for how to implement it. You can use both the assignment instructions and your technical design document as context.  Since implementation plans can get lengthy, you may be pushing up against the context limits of your coding agent of choice. A nice "trick" is to break your task into smaller sub-tasks, and then use agents to do each sub-task. Then no single instance of the coding agent needs to store the full code base and plan in its context.  As with the technical design document, you should iterate until you are 100% happy with the plan.  Importantly, you should include in your plan a way of verifying that everything is working correctly.

4. Then let your model "loose" on the problem and have it **draft a solution**.  Provide the assignment, technical design document, and implementation plan as context.  It's highly likely that the first solution your coding agent comes up with will be wrong in important ways-- it might not run, it might not do what you asked, you might have had a conceptual bug in your understanding that propagated to the model's solution, and so on.  That's where you should turn to the verification checks from your implementation plan.  In addition to making sure those checks "pass," you should also (when you're creating chatbots or other interactive applications, like in this assignment) *use it yourself*. Pretend you're *using* your chatbot (e.g., pretend you're me, and you're trying to stress test the implementation). Does the code behave like you expect? Does the code break down in unexpected ways? Does it break down in *expected* ways? Are there any pieces that you don't understand fully?

## Learning Objectives

By the end of this assignment, you will be able to:

1. Implement a rule-based chatbot using pattern matching and text transformations
2. Explain how ELIZA works, including its substitutions, synonyms, and decomposition and reassembly rules
3. Analyze conversations by testing ELIZA on many different kinds of inputs
4. Compare simple and complex approaches to building chatbots
5. Discuss the psychology of how people interact with computers (e.g., the ELIZA effect, and our habit of treating programs like people)
6. Reflect on what a conversation actually requires, versus what's enough to make it look like somebody understands you
7. Explain how early AI relates to the systems we use today

## Background

### The ELIZA Effect

Weizenbaum's secretary watched him build ELIZA, so she knew (roughly) what it was. She still asked him to leave the room so that she could talk to it in private! Other people told it intimate details about their lives, and some of them wouldn't believe that it was "just" following rules. Weizenbaum was shocked by all of this. We now call it the ELIZA effect, and it comes up a lot with today's chatbots, too. You may have even felt it yourself.

### How ELIZA Works

ELIZA does four things:

1. **Pattern matching**: it looks for keywords and patterns in what the user types
2. **Text transformations**: it swaps some words for others, both before and after matching
3. **Template responses**: it builds its replies by filling in templates that somebody wrote ahead of time
4. **(Almost) no context**: it has one simple memory rule (the patterns marked with `$`), and otherwise it treats every message as though it were the first one

This works surprisingly well for a therapist, since turning your own words back into a question is something that a Rogerian therapist might really do.

## Part 1: Implementation

Your chatbot needs to do each of the following things. The first step describes the rules file, which you'll need for all of the others.

### 1. Read the Rules from a File

All of ELIZA's rules are in [`instructions.txt`](instructions.txt). You'll write a parser that reads this file into a data structure that the rest of your code can use. Your parser should take the file's path as an input, so that your chatbot can also be used with other rules files.

Each line starts with a label:

| Line | What it means |
|-|-|
| `initial:` and `final:` | Greetings and goodbyes. There can be several of each, and you can pick any one of them. |
| `quit:` | A word that ends the conversation |
| `pre: dont don't` | Before matching, replace the first word with the rest of the line |
| `post: me you` | The same idea, but for the words that go back into the reply |
| `synon: sad unhappy depressed sick` | A group of synonyms. The first word is the group's name (and it's also in the group). |
| `key: remember 5` | A keyword and its rank. Higher ranks win. If there's no number, the rank is 0. |
| `decomp:` | A pattern (or "decomposition rule") for the keyword above it. Try a keyword's patterns in order, and use the first one that matches. |
| `reasmb:` | A reply (or "reassembly rule") for the pattern above it |

Patterns and replies can also include these symbols:

| Symbol | What it means |
|-|-|
| `*` | Any sequence of words, including no words at all |
| `@sad` | Any one word from the "sad" group |
| `(2)` | In a reply, the words that were captured by the second numbered part of the pattern. Every `*` and every `@` word counts as a part, from left to right, starting with `(1)`. |
| `$` | At the start of a pattern, save this reply for later instead of using it now (see [step 6](#6-pattern-matching)) |
| `goto what` | In place of a reply, use the rules for the keyword `what` instead |

### 2. Start with a Greeting

When the chatbot starts, it should display one of the `initial` lines from the rules file. For example:
```
Welcome. What brings you here today?
```
(The rules file puts a space before some of its punctuation marks. You can take those spaces out or leave them in.)

### 3. Implement the Conversation Loop

Your chatbot should keep asking for input and responding to it, until the user types one of the quit words from the rules file (e.g., `bye` or `quit`).

### 4. Pre-Substitutions

Before looking for keywords, convert the user's message to lowercase and take out the punctuation. Then apply the **pre-substitutions**, which replace some words with others that are easier for the rules to handle. For example:
- `dont` → `don't`
- `recollect` → `remember`

### 5. Synonym Handling

The rules file lists groups of words that should be treated as equivalent. For example, "sad", "unhappy", "depressed", and "sick" are all in the "sad" group, so `@sad` in a pattern matches any one of them.

Synonyms only affect matching. Don't change the user's message itself! If somebody types "I am unhappy", the pattern `* i am * @sad *` should match, but the reply should still say "unhappy". (There's also a group that includes "am", "is", "are", and "was", so if you replaced every word with its group's name, "I am" would turn into "I be" and the pattern wouldn't match anymore.)

### 6. Pattern Matching

This is the core of the chatbot. For each message:

1. Find all of the keywords in the message, and start with the one that has the highest rank. If two keywords have the same rank, use whichever one comes first in the message.
2. Try that keyword's patterns in order. If none of them match, move on to the next keyword.
3. When a pattern matches, split the message into the pattern's numbered parts, and use one of its replies. Weizenbaum's ELIZA works through each pattern's replies in order (and then starts over), so that it doesn't repeat itself right away. You can do it that way, or pick a reply at random.
4. If the matching pattern starts with `$`, save its reply and then keep looking for one to use now. When a later message doesn't match anything, use a saved reply if you have one.

For example, suppose the user says, "I am feeling sad." The decomposition rule `* i am * @sad *` matches. Part 1 is empty, part 2 is "feeling", and part 3 is "sad". The first reassembly rule is `I am sorry to hear that you are (3) .`, so the reply is "I am sorry to hear that you are sad."

### 7. Post-Substitutions

If the chatbot repeated the user's words back exactly, "me" and "you" would be the wrong way around. **Post-substitutions** fix this by swapping words like these:
- `i` → `you`
- `your` → `my`

Only apply them to the words you captured from the user, *before* you put those words into the reassembly rule. The rest of the reply is already written from the chatbot's point of view, so swapping words there would break it. Also, swap each word just once (otherwise "me" could turn into "you" and then right back into "me").

For example, if the user says, "My dog hates me," then the pattern `* my *` captures "dog hates me". The post-substitutions turn that into "dog hates you". The reassembly rule is `Your (2) ?`, so the chatbot responds with, "Your dog hates you?"

### 8. Generate Responses and Continue the Loop

Display the response, and then go back to waiting for the user. If nothing matches (and there isn't a saved reply to use), choose a default response. These are listed under the special keyword `xnone`. For example:
```
I'm not sure I understand you fully.
```

### 9. Quit and Final Message

When the user types one of the quit words, print one of the `final` lines and stop. For example:
```
See you again next week.
```

### Example Conversation

Your chatbot should be able to handle a conversation like this one:

```
Chatbot: Welcome. What brings you here today?
User: I am feeling sad.
Chatbot: I am sorry to hear that you are sad.
User: I can't stop thinking about my family.
Chatbot: Tell me more about your family.
User: bye
Chatbot: That will be $200.
```

### Implementation Requirements

- **No hard-coded responses**: Every message, rule, and pattern should be read in from the rules file when you start up a new chatbot. Your code should also work with other files that follow the same format, even if they have different words, or a different number of rules. I'll test your chatbot using a rules file that it hasn't seen before.
- **Code quality**: Organize your code into functions or classes, and add comments. Use markdown cells to explain how your approach works. You don't need to organize your code in the same way as the template.
- **No waiting for typing**: When I choose "Run all", a call to `input()` will make the notebook stop and wait for somebody to type something. Please leave `chat(rules)` commented out in the notebook you turn in, and show a scripted conversation instead (the template has a cell for this). It should include your chatbot's greeting and its goodbye.

## Part 2: Analysis and Exploration

Once your chatbot is working, use it to explore what ELIZA does well and where it breaks down.

### 1. Conversation Testing (Required)

Test your chatbot using at least 5 different conversations (one of each kind):

a) **Typical therapy session**: Discuss feelings, family, or dreams (this is what ELIZA was designed for)

b) **Technical/factual questions**: Ask about facts, math problems, or technical information

c) **Casual conversation**: Try small talk about the weather, hobbies, or daily life

d) **Adversarial testing**: Try to "break" ELIZA using unusual inputs, edge cases, or nonsense

e) **Emotional depth**: Stay on a single topic across multiple turns

Come up with these conversations yourself, rather than asking AI for examples. For each one:
- Include the full transcript, using replies from your own chatbot
- Describe what worked and what didn't
- Say which patterns matched (or failed to match)
- Point out where ELIZA seems "intelligent", and where the illusion breaks

### 2. The ELIZA Effect Analysis (Required)

What is it like to talk to your chatbot? Answer these three questions (500-1000 words in total), and support your answers with an example or two:

a) **When does ELIZA feel human?**
   - Which specific responses make it seem like ELIZA understands you?
   - Which conversational techniques work best (e.g., reflecting your words back, or asking questions)?
   - How does it matter that ELIZA is supposed to be a therapist?

b) **When does the illusion break?**
   - What inputs reveal ELIZA's limitations?
   - What kinds of context does ELIZA lose track of?
   - What happens to the experience when its responses start to repeat?

c) **Modern parallels**
   - How do modern chatbots create similar illusions?
   - What techniques do they use beyond pattern matching?
   - When do modern systems still act like ELIZA?

### 3. Pattern Analysis (Required)

Look closely at ELIZA's rules (500-1000 words in total), and use examples from `instructions.txt`:

a) **Pattern effectiveness**
   - Which patterns are the most useful?
   - Which keywords have priority (i.e., higher ranks)?
   - Why might some patterns be prioritized over others?

b) **Coverage gaps**
   - What topics or types of conversation aren't covered?
   - What new patterns would improve ELIZA's performance?
   - How would you extend the rules?

c) **Substitution impact**
   - How do the pre- and post-substitutions affect the responses?
   - Find some examples where the substitutions are critical
   - What happens if they're applied incorrectly?

### 4. Comparison with Modern Chatbots (Required)

Compare your chatbot to a modern one (500-1000 words in total, not counting excerpts from your conversations):

a) **Choose a comparison system**
   - ChatGPT (or a similar LLM-based chatbot)
   - A simple chatbot library (ChatterBot, Rasa, etc.)
   - Another student's enhanced ELIZA (if available)
   - Another [demo model](https://context-lab.com/llm-course/demos/chatbot-evolution/) from this course

b) **Side-by-side testing**
   - Use the same prompts with both systems
   - Compare the quality, coherence, and relevance of their responses
   - Include at least 3 example conversations (10+ turns each). If the other chatbot is on a website, you can paste its replies into your notebook. Try to really find the limits of each model and *also* find what each model does especially well.

c) **Analysis**
   - What can the modern system do that ELIZA can't?
   - Are there any situations where ELIZA does about as well?
   - What would it take to close the gap?  E.g., if we could just be a bit more clever, or if we had enough time, could we (in principle) write down enough ELIZA-style rules to achieve performance comparable to today's best chatbots?  Or is something "more" needed? What do you think that *something* is?

## Part 3: Reflection and Insights (Required)

Write a reflection (500-1000 words in total) on the four topics below. There aren't any right answers here, but I'd like to hear your reasons for whatever you end up saying. Please write this part yourself, in your own words, without using AI.

1. **What is conversation?**
   - What does ELIZA reveal about the nature of conversation?
   - Can pattern matching alone count as "conversation"?
   - What do people have that ELIZA is missing?

2. **Understanding vs. simulation**
   - Does ELIZA "understand" anything? Why or why not?
   - What would it take for a system to truly understand language?
   - How could we tell whether modern LLMs "understand" or just simulate understanding?

3. **The gap to modern AI**
   - What are the main limitations of rule-based approaches?
   - What advances made modern chatbots possible?
   - What problems are still unsolved, even with modern systems?

4. **Ethical implications**
   - Should people be told when they're talking to a bot?
   - What are the risks of systems that simulate understanding?
   - How do Weizenbaum's concerns apply to today's AI?

## Part 4: Extensions (Optional Bonus)

Choose one or more extensions to enhance your ELIZA. Each is worth +1 point if you get it working and explain it, up to +5 in total (the assignment is out of 100). The memory rule (`$`) doesn't count as an extension, since it's part of the basic rules file.

### Extension 1: Advanced Pattern Matching

Implement improved pattern matching using:
- **Regular expressions** instead of simple wildcards
- **Part-of-speech tagging** to match grammatical patterns
- **Named entity recognition** to identify people, places, etc.

Compare the enhanced version with your original implementation.

### Extension 2: Emotional State Tracking

Add a simple emotion tracking system:
- Detect emotional words (happy, sad, angry, etc.)
- Track emotional state across conversation turns
- Adjust responses based on detected emotion
- Visualize emotional trajectory of the conversation

### Extension 3: Conversation Analytics

Build analytics for ELIZA conversations:
- Track which patterns match most frequently
- Measure conversation length and depth
- Identify common conversation topics
- Detect when users disengage or get frustrated

Create visualizations of these metrics across multiple conversations.

### Extension 4: Simple Transformer Comparison

Implement a minimal transformer-based chatbot:
- Fine-tune a small model (GPT-2, DistilGPT-2) on therapy conversations
- Compare with ELIZA on the same test conversations
- Analyze where each system excels
- Measure computational costs vs. performance gains

### Extension 5: Hybrid System

Create a hybrid system that combines:
- ELIZA's pattern matching for structure
- Modern natural language understanding (NLU) tools, for working out what the user means
- Template responses with learned variations
- Memory of conversation context

Document design decisions and performance improvements.

## Deliverables

You'll turn in one notebook. Here's what goes in it, and how much each part is worth:

1. **Implementation (40%)**: a complete, working chatbot that handles all of the types of rules in `instructions.txt`, with clean, commented code, and markdown cells that explain your approach
2. **Conversation examples (20%)**: a diverse set of transcripts. For each one, explain which patterns matched, and discuss the successes and failures.
3. **Analysis (25%)**: your analyses of the ELIZA effect, the patterns, and the modern chatbot (with examples), including why ELIZA works or fails
4. **Reflection (10%)**: your thoughts on all four topics, including how they connect to modern AI
5. **Presentation (5%)**: a notebook that's organized and easy to read, and that runs without errors in Google Colab

Any figures should be saved as ordinary pictures in the notebook (e.g., using matplotlib). Interactive figures (e.g., from plotly) won't show up when I look at your work.

## Presenting Your Work (50 points)

You'll present this assignment during the X-hour on **Thursday, January 28 (12:15–1:05)**. You'll have about 10 minutes:

1. **Run your chatbot live** (about 3 minutes, 10 points). Show us a conversation, using the "Live demo" section of your notebook. Please also share a link, so that the whole class can chat with your ELIZA.
2. **Walk us through part of your code** (about 5 minutes, 25 points). I'll choose the part at random, and you'll find out what it is when it's your turn. Everyone will get a different part. You'll put your notebook on the screen, and tell us what the idea is, how *your* code carries it out, what you tested, and how we can see that it works. You can run your code and draw on the whiteboard, but you won't be able to use notes or AI. Have your full notebook open and already run before class starts (the copy that you share for the demo won't have everything in it).
3. **Answer questions** from me and your classmates (about 2 minutes, 15 points).

The best way to prepare is to make sure that you understand how *all* of your notebook works. Try explaining each part out loud, without looking at your code!

### Sharing Your Demo

Your repository is private, so your classmates can't open it. To make a link that they can use:

1. In Colab, choose **File > Save a copy in Drive**.
2. In the copy, delete everything except the setup, your code from Part 1, and the "Live demo" section. (Nobody else needs to see your analysis or your reflection.)
3. Uncomment the last line of the demo, so that people can type to your chatbot.
4. Click **Share**, change "Restricted" to "Anyone with the link", and copy the link.
5. Open the link in a private browser window to make sure that it opens. Then run the whole copy in a fresh session. It should take less than 2 minutes to get to the first greeting.
6. Post your link on Discord on the day of the session, before 12:15.

If your notebook is late, or if you can't make it to the session, you'll present to me during an office hour within 1 week of the X-hour. The [syllabus](https://context-lab.com/llm-course/syllabus/) has the details.

---

## Evaluation Criteria

If you meet all of the requirements, you'll earn a solid "B." To move into (potential) "A" territory, you'll need to go above and beyond, or go especially deep into one or more parts of the assignment. If you're not sure what that might look like, please ask me!

The [syllabus](https://context-lab.com/llm-course/syllabus/) has the grading scale, and it explains how the grading process works.

Your notebook is scored out of 100 points, using the categories below. That score counts for 50 of the 100 points for this assignment, and your presentation is worth the other 50. For example, if you earn 90 points for your notebook and 43 for your presentation, your grade would be 0.5 × 90 + 43 = 88. Bonus points only count if you earn at least 20 of the 25 walkthrough points. (The "Presentation" category below is about how your notebook looks and reads, not your live presentation.)

### Technical Implementation (40 points)

- **Core ELIZA functionality** (25 pts)
  - Pattern matching with decomposition/reassembly (8 pts)
  - Pre- and post-substitutions (6 pts)
  - Synonym handling (6 pts)
  - Conversation loop with greeting/quit (5 pts)
- **Code quality** (10 pts): Is your code organized and commented? Did you explain how it works?
- **Completeness** (5 pts): Do all of the features work correctly?

### Conversation Examples and Testing (20 points)

- **Diversity of tests** (8 pts): Did you cover all five kinds of conversation?
- **Documentation** (7 pts): Are your transcripts clear, and did you analyze them?
- **Insights** (5 pts): What did you notice about how the patterns behave?

### Analysis (25 points)

- **ELIZA effect analysis** (8 pts): Did you look closely at the psychology of talking to ELIZA?
- **Pattern analysis** (7 pts): Do you understand what the rules do, and how well they work?
- **Modern comparison** (10 pts): Was your comparison fair and thorough?

### Reflection (10 points)

- **Depth of thought** (5 pts): Did you engage with the questions, and give reasons for your answers?
- **Connections** (3 pts): Did you link ELIZA to modern AI systems?
- **Clarity** (2 pts): Is it well written and organized?

### Presentation (5 points)

- **Organization** (2 pts): Is the notebook in a sensible order?
- **Formatting** (2 pts): Is it easy to read?
- **Completeness** (1 pt): Does it run without errors?

**Total: 100 points** (plus any bonus points)

## Tips for Success

### Getting Started

1. **Read Weizenbaum's paper first.** It'll help you understand why ELIZA was designed the way it was.
2. **Look through `instructions.txt`** before you write your parser.
3. **Start tiny.** Get 2-3 patterns working before you try the full rules file, and test each piece as you go.
4. **Play with the class demo.** My [reference implementation](https://context-lab.com/llm-course/demos/eliza/) has a rule breakdown tab that shows you what happens to your message at each step, and a rule editor tab where you can change the rules.

### If Something Isn't Working

Print out which keyword, pattern, and reply your chatbot chose. Then work through the same message by hand and see where the two disagree. It also helps to try some edge cases (e.g., an empty message, a really long one, or lots of special characters), and to compare your responses to the demo's. The most common mistakes I'd look for are checking the keywords in the wrong order (higher ranks go first), forgetting that `*` can match nothing at all, and losing the captured words on the way to the reply. Captured words can stay in lowercase, but the rest of the reply should keep the capital letters from the rules file.

### Making Your Analysis Stand Out

When you tell me that something worked (or didn't), show me the example you're thinking of and then explain why it happened. I'd also love to see some tests that I wouldn't have thought of. If you got stuck, or if there's something your chatbot can't do, it's OK to say so.

### Time Management

Here's one way to break up the work:

- **Days 1-2**: Implement the chatbot
- **Days 3-4**: Run your conversations, and write your analyses of the ELIZA effect and the patterns
- **Days 5-6**: Compare your chatbot to a modern one, and write your reflection
- **Day 7**: Clean up your notebook, test it in a fresh Colab session, and turn it in

You don't need to finish each step before starting the next one. For example, your test conversations will probably turn up some bugs that you'll want to go back and fix.

## Resources and References

### Essential Reading

1. **Weizenbaum, J. (1966)**. "ELIZA: A Computer Program For the Study of Natural Language Communication Between Man and Machine"
   - [PDF Link](https://web.stanford.edu/class/cs124/p36-weizenabaum.pdf)
   - **Read this first!** It explains the design, and how the rules work

### Additional Context

2. **Weizenbaum, J. (1976)**. "Computer Power and Human Reason: From Judgment to Calculation"
   - [About the book](https://en.wikipedia.org/wiki/Computer_Power_and_Human_Reason)
   - Weizenbaum's later reflections on ELIZA and AI ethics
   - Relevant to your reflection

3. **Hofstadter, D. (1995)**. "Fluid Concepts and Creative Analogies: Computer Models of the Fundamental Mechanisms of Thought"
   - [About the book](https://en.wikipedia.org/wiki/Fluid_Concepts_and_Creative_Analogies)
   - Chapter on the copycat program and understanding vs. simulation

4. **Turkle, S. (2011)**. "Alone Together: Why We Expect More from Technology and Less from Each Other"
   - [Review of the book](https://link.springer.com/article/10.1007/s10615-014-0511-4)
   - Modern examination of human-computer emotional connections

### Technical Resources

- **ELIZA Online Implementations**: Helpful for seeing expected behavior
  - [context-lab.com/llm-course/demos/eliza](https://context-lab.com/llm-course/demos/eliza/)

- **Google Colaboratory**: Setup-free tool for writing and running code on Google Cloud machines
  - [Link](https://colab.research.google.com/)
  - Your assignment **must** run in Google Colaboratory: to test it, press the "Run all" button, or select "Runtime" > "Run all" from the menu. Make sure that *all* parts of the notebook run without crashing before you submit!

- **Dartmouth GenAI**: Free access to LLMs that can help with coding (only for Dartmouth students, faculty, and staff)
  - [Link (requires Dartmouth NetID)](https://chat.dartmouth.edu/)

- **OpenCode**: Command line interface for vibe coding
  - [Link](https://opencode.ai/)
  - Suggested plugin: [oh-my-opencode](https://github.com/code-yeongyu/oh-my-opencode)
  - Supports many providers and models, including local models

- **LM Studio**: Run open models on your own computer
  - [Link](https://lmstudio.ai/)
  - Suggested model (depending on your machine's power): [gpt-oss](https://lmstudio.ai/models/gpt-oss)

- **Antigravity**: Code development environment designed to facilitate interactions with AI agents
  - [Link](https://antigravity.google/)

- **Python String Methods**: Essential for text manipulation
  - [Python String Documentation](https://docs.python.org/3/library/stdtypes.html#string-methods)

- **Regular Expressions** (for bonus extensions):
  - [Python re module](https://docs.python.org/3/library/re.html)
  - [RegexOne Tutorial](https://regexone.com/)

### Modern Chatbot Comparisons

- **ChatGPT**: [chat.openai.com](https://chat.openai.com) - For comparison testing
- **Claude**: [claude.ai](https://claude.ai) - Another modern system to compare
- **Replika**: [replika.com](https://replika.com/) - Example of modern "therapeutic" chatbot
- **Evergreen**: [evergreenai.dartmouth.edu](https://evergreenai.dartmouth.edu/) - Dartmouth's version of AI-powered therapy!

### Course Materials

- [**Weeks 1–2 Lecture Slides**](https://context-lab.com/llm-course/#week1): Review pattern matching and ELIZA discussion
- **Course Readings**: [Weizenbaum (1966)](https://web.stanford.edu/class/cs124/p36-weizenabaum.pdf), along with [Fedorenko et al. (2024)](https://www.nature.com/articles/s41586-024-07522-w) and [Lupyan et al. (2020)](https://doi.org/10.1016/j.tics.2020.08.005) on language and thought

### Going Deeper (Optional)

- [**Searle, J. (1980)**](http://www.cse.buffalo.edu/~rapaport/Papers/Papers.by.Others/Searle/searle80-MindsBrainsProgs-BBS.pdf). "Minds, Brains, and Programs" - The Chinese Room argument
- [**Turing, A. (1950)**](https://ebiquity.umbc.edu/get/a/publication/1389.pdf). "Computing Machinery and Intelligence" - The original Turing Test
- [**Bender & Koller (2020)**](https://aclanthology.org/2020.acl-main.463.pdf). "Climbing towards NLU: On Meaning, Form, and Understanding in the Age of Data"

## Submission

### Getting Your Repository

I'll make a private repository for you for this assignment, and GitHub will email you an invitation. You'll need to accept the invitation before you can see your repository (or push anything to it). If you can't find the email, try checking your spam folder. Invitations run out after a week, so if yours stops working, please let me know and I'll send you another one.

Your repository will be called `ContextLab/eliza-llm-course-YOUR_USERNAME`, and it starts out as a copy of [this template](https://github.com/ContextLab/eliza-llm-course).

### Turning In Your Notebook

Your repository already has a notebook in it, called `Assignment1_ELIZA.ipynb`. That's the file you'll fill in and turn in. Please keep its name (and turn in just the one notebook), so that I know which file to grade!

**If you're working in Google Colab** (this is what I'd recommend):

1. Go to your repository on GitHub and click on `Assignment1_ELIZA.ipynb`. Then click the "Open in Colab" badge at the top.
2. Click **Copy to Drive** (at the top of the page). The badge opens the class template, which you can't save changes to, so do this *before* you start working.
3. Work on your copy. When you're ready to turn it in, choose **Runtime > Run all**, and make sure that everything runs without any errors.
4. Choose **File > Save a copy in GitHub**. Select your repository and the `main` branch, change the file path to `Assignment1_ELIZA.ipynb` (Colab adds "Copy_of_" to the beginning), and click **OK**.

The first time you do this, Colab will ask to connect to your GitHub account. If your repository isn't in the list, open Colab's settings (the gear icon), click **GitHub**, and check "Access private repositories and organizations".

**If you're working on your own computer**, clone your repository, work on the notebook there, and then push it:

```bash
git clone https://github.com/ContextLab/eliza-llm-course-YOUR_USERNAME.git
cd eliza-llm-course-YOUR_USERNAME
# ...work on Assignment1_ELIZA.ipynb, and save it with its outputs...
git add Assignment1_ELIZA.ipynb
git commit -m "Complete Assignment 1"
git push
```

If any of this is new to you, my [GitHub tutorial](https://github.com/ContextLab/llm-course/blob/main/admin/github-tutorial.md) goes through each step.

**However you turned it in, please check that it worked.** Open your repository on [github.com](https://github.com) and click on your notebook. You should see your finished work there, including the outputs of your code. If you can't see it, then I can't either! You don't need to turn in anything on Canvas.

### Deadline

This assignment is due on **January 25, 2027 at 11:59 PM EST**. I'll grade the last version you pushed before the deadline. Problem sets lose 10 points (out of 100) for each week late, rounded up to the nearest whole week. The [syllabus](https://context-lab.com/llm-course/syllabus/) has the details. Once you get your grade back, you can also revise your work and [ask for a regrade](https://github.com/ContextLab/llm-course/blob/main/admin/github-tutorial.md#asking-for-a-regrade) (once per problem set).

### AI Disclaimer Statement

Please fill in the "AI disclaimer" section at the end of your notebook. In a few sentences, tell me what you did versus what AI did. For example: *"I designed the experiments and wrote the discussion. Claude wrote the plotting code, which I tested and edited. I have reviewed everything in this submission."* If you didn't use AI, just say so.

### Before You Submit

Please check that your notebook:

- Runs from start to finish without errors in a fresh Colab session, with all of its imports and installations included, and without waiting for anybody to type
- Loads `instructions.txt` (the template already has code for this)
- Has all five conversations, all three analyses, and your reflection
- Shows the outputs of your code (I'll be looking at the saved results and figures)
- Doesn't have any leftover template text
- Has a "Live demo" section that works
- Has a filled-in "AI disclaimer" section that also says who you worked with (if anyone)

## Academic Integrity

You may:
- Use AI tools (e.g., ChatGPT, Claude, or Copilot) to help you write and debug code
- Discuss concepts and approaches with your classmates
- Search for online tutorials and ELIZA resources
- Ask questions in class, in office hours, or on Discord

You must:
- Write your own code and analysis (even if AI helped you with it)
- Understand every line of code you submit
- Write your reflection in your own words (do *not* use generative AI for this part)
- Submit original conversation examples and analysis (do *not* use generative AI to come up with your conversation examples)
- Cite any significant code snippets that you adapt from other sources

The [syllabus](https://context-lab.com/llm-course/syllabus/) has the full AI policy, including what happens if somebody doesn't follow it.

## Questions?

This page, Weizenbaum's paper, and the slides from Weeks 1–2 are good places to start. If you're still stuck, please post your question on Discord, come to my office hours, or send me an email. Have fun with this one!
