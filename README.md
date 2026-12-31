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

I designed this to be about a week of work, and you'll have a bit longer than that to do it (January 13 to January 25). I'd strongly recommend using a coding agent to help with the code, and there's a description of [what works well for me](#vibe-coding-is-encouraged) under the tips.

## Learning Objectives

By the end of this assignment, you will be able to:

- Build a rule-based chatbot, and explain how its substitutions, synonyms, and decomposition and reassembly rules work
- Analyze conversations by testing ELIZA on many different kinds of inputs
- Compare simple and complex approaches to building chatbots, and explain how early AI relates to the systems we use today
- Discuss the psychology of how people interact with computers (e.g., the ELIZA effect, and our habit of treating programs like people)
- Reflect on what a conversation actually requires, versus what's enough to make it look like somebody understands you

---

## Background

### The ELIZA Effect

Weizenbaum's secretary watched him build ELIZA, so she knew (roughly) what it was. She still asked him to leave the room so that she could talk to it in private! Other people told it intimate details about their lives, and some of them wouldn't believe that it was "just" following rules. Weizenbaum was shocked by all of this. We now call it the ELIZA effect, and it comes up a lot with today's chatbots, too. You may have even felt it yourself.

### How ELIZA Works

ELIZA looks for keywords and patterns in what the user types, and swaps some words for others (both before and after matching). It builds its replies by filling in templates that somebody wrote ahead of time. It has one simple memory rule (the patterns marked with `$`), and otherwise it treats every message as though it were the first one.

This works surprisingly well for a therapist, since turning your own words back into a question is something that a Rogerian therapist might really do.

---

## Part 1: Implementation

Your chatbot needs to do each of the following things.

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
| `$` | At the start of a pattern, save this reply for later instead of using it now (see [step 5](#5-pattern-matching)) |
| `goto what` | In place of a reply, use the rules for the keyword `what` instead |

### 2. Run the Conversation

When the chatbot starts, it should display one of the `initial` lines from the rules file (e.g., "Welcome. What brings you here today?"). Then it should keep asking for input and responding to it, until the user types one of the quit words from the rules file (e.g., `bye` or `quit`). At that point, print one of the `final` lines (e.g., "See you again next week.") and stop.

The rules file puts a space before some of its punctuation marks. You can take those spaces out or leave them in.

### 3. Pre-Substitutions

Before looking for keywords, convert the user's message to lowercase and take out the punctuation. Then apply the **pre-substitutions**, which replace some words with others that are easier for the rules to handle. For example:
- `dont` → `don't`
- `recollect` → `remember`

### 4. Synonym Handling

The rules file lists groups of words that should be treated as equivalent. For example, "sad", "unhappy", "depressed", and "sick" are all in the "sad" group, so `@sad` in a pattern matches any one of them.

Synonyms only affect matching. Don't change the user's message itself! If somebody types "I am unhappy", the pattern `* i am * @sad *` should match, but the reply should still say "unhappy". (There's also a group that includes "am", "is", "are", and "was", so if you replaced every word with its group's name, "I am" would turn into "I be" and the pattern wouldn't match anymore.)

### 5. Pattern Matching

This is the core of the chatbot. For each message:

1. Find all of the keywords in the message, and start with the one that has the highest rank. If two keywords have the same rank, use whichever one comes first in the message.
2. Try that keyword's patterns in order. If none of them match, move on to the next keyword.
3. When a pattern matches, split the message into the pattern's numbered parts, and use one of its replies. Weizenbaum's ELIZA works through each pattern's replies in order (and then starts over), so that it doesn't repeat itself right away. You can do it that way, or pick a reply at random.
4. If the matching pattern starts with `$`, save its reply and then keep looking for one to use now. When a later message doesn't match anything, use a saved reply if you have one.

For example, suppose the user says, "I am feeling sad." The decomposition rule `* i am * @sad *` matches. Part 1 is empty, part 2 is "feeling", and part 3 is "sad". The first reassembly rule is `I am sorry to hear that you are (3) .`, so the reply is "I am sorry to hear that you are sad."

### 6. Post-Substitutions

If the chatbot repeated the user's words back exactly, "me" and "you" would be the wrong way around. **Post-substitutions** fix this by swapping words like these:
- `i` → `you`
- `your` → `my`

Only apply them to the words you captured from the user, *before* you put those words into the reassembly rule. The rest of the reply is already written from the chatbot's point of view, so swapping words there would break it. Also, swap each word just once (otherwise "me" could turn into "you" and then right back into "me").

For example, if the user says, "My dog hates me," then the pattern `* my *` captures "dog hates me". The post-substitutions turn that into "dog hates you". The reassembly rule is `Your (2) ?`, so the chatbot responds with, "Your dog hates you?"

### 7. Default Responses

If nothing matches (and there isn't a saved reply to use), choose a default response. These are listed under the special keyword `xnone` (e.g., "I'm not sure I understand you fully.").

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

### Deliverables for Part 1
- A complete, working chatbot that handles all of the types of rules in `instructions.txt`
- Clean, commented code, with markdown cells that explain your approach
- A scripted conversation, from greeting to goodbye

---

## Part 2: Analysis and Exploration

Once your chatbot is working, use it to explore what ELIZA does well and where it breaks down. All four of these sections are required.

### 1. Conversation Testing

Test your chatbot using at least 5 different conversations (one of each kind):

- **Typical therapy session**: Discuss feelings, family, or dreams (this is what ELIZA was designed for)
- **Technical/factual questions**: Ask about facts, math problems, or technical information
- **Casual conversation**: Try small talk about the weather, hobbies, or daily life
- **Adversarial testing**: Try to "break" ELIZA using unusual inputs, edge cases, or nonsense
- **Emotional depth**: Stay on a single topic across multiple turns

Come up with these conversations yourself, rather than asking AI for examples. For each one:

- Include the full transcript, using replies from your own chatbot
- Describe what worked and what didn't
- Say which patterns matched (or failed to match)
- Point out where ELIZA seems "intelligent", and where the illusion breaks

### 2. The ELIZA Effect

What is it like to talk to your chatbot? Answer these three questions (500-1000 words in total), and support your answers with an example or two:

- **When does ELIZA feel human?**
  - Which specific responses make it seem like ELIZA understands you?
  - Which conversational techniques work best (e.g., reflecting your words back, or asking questions)?
  - How does it matter that ELIZA is supposed to be a therapist?
- **When does the illusion break?**
  - What inputs reveal ELIZA's limitations?
  - What kinds of context does ELIZA lose track of?
  - What happens to the experience when its responses start to repeat?
- **Modern parallels**
  - How do modern chatbots create similar illusions?
  - What techniques do they use beyond pattern matching?
  - When do modern systems still act like ELIZA?

### 3. Pattern Analysis

Look closely at ELIZA's rules (500-1000 words in total), and use examples from `instructions.txt`:

- **Pattern effectiveness**
  - Which patterns are the most useful?
  - Which keywords have priority (i.e., higher ranks)?
  - Why might some patterns be prioritized over others?
- **Coverage gaps**
  - What topics or types of conversation aren't covered?
  - What new patterns would improve ELIZA's performance?
  - How would you extend the rules?
- **Substitution impact**
  - How do the pre- and post-substitutions affect the responses?
  - Find some examples where the substitutions are critical
  - What happens if they're applied incorrectly?

### 4. Comparison with Modern Chatbots

Compare your chatbot to a modern one (500-1000 words in total, not counting excerpts from your conversations).

First, **choose a system to compare it with**:

- ChatGPT (or a similar LLM-based chatbot)
- A simple chatbot library (ChatterBot, Rasa, etc.)
- Another student's enhanced ELIZA (if available)
- Another [demo model](https://context-lab.com/llm-course/demos/chatbot-evolution/) from this course

Next, **test them side by side**. Use the same prompts with both systems, and compare the quality, coherence, and relevance of their responses. Include at least 3 example conversations (10+ turns each). If the other chatbot is on a website, you can paste its replies into your notebook. Try to really find the limits of each model and *also* find what each model does especially well.

Then **explain what you found**:

- What can the modern system do that ELIZA can't?
- Are there any situations where ELIZA does about as well?
- What would it take to close the gap? E.g., if we could just be a bit more clever, or if we had enough time, could we (in principle) write down enough ELIZA-style rules to achieve performance comparable to today's best chatbots? Or is something "more" needed? What do you think that *something* is?

### Deliverables for Part 2
- The transcripts from your five kinds of conversations, with your explanations of which patterns matched, and what succeeded and failed
- Your three analyses (with examples), including why ELIZA works or fails
- At least 3 side-by-side conversations with the other chatbot

---

## Part 3: Reflection

Write a reflection (500-1000 words in total) on the four topics below. This part is required. There aren't any right answers here, but I'd like to hear your reasons for whatever you end up saying. Please write this part yourself, in your own words, without using AI.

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

### Deliverables for Part 3
- Your thoughts on all four topics, including how they connect to modern AI (500-1000 words in total)

---

## Part 4: Extensions (Optional Bonus)

If you'd like to take your ELIZA further, choose one or more of these extensions. Each is worth +1 point if you get it working and explain it, up to +5 in total (the assignment is out of 100). The memory rule (`$`) doesn't count as an extension, since it's part of the basic rules file.

1. **Advanced pattern matching**: Improve the pattern matching, using tools like regular expressions (instead of simple wildcards), part-of-speech tagging (to match grammatical patterns), or named entity recognition (to identify people, places, etc.). Compare the enhanced version with your original.
2. **Emotional state tracking**: Detect emotional words (happy, sad, angry, etc.), track the emotional state across turns, and adjust the responses to match. Visualize the emotional trajectory of the conversation.
3. **Conversation analytics**: Track which patterns match most often, measure the length and depth of conversations, identify common topics, and detect when users disengage or get frustrated. Create visualizations of these metrics across multiple conversations.
4. **Simple transformer comparison**: Implement a minimal transformer-based chatbot by fine-tuning a small model (GPT-2, DistilGPT-2) on therapy conversations. Compare it with ELIZA on the same test conversations. Analyze where each system excels, and measure the computational costs versus the gains in performance.
5. **Hybrid system**: Combine ELIZA's pattern matching (for structure) with modern natural language understanding (NLU) tools (for working out what the user means), template responses with learned variations, and a memory of the conversation's context. Document your design decisions, and what improved.

### Deliverables for Part 4
- For each extension you choose, working code and an explanation

---

## Submission Guidelines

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

Please fill in the "AI disclaimer" section at the end of your notebook. In a few sentences, tell me what you did versus what AI did. For example: *"I designed the experiments and wrote the discussion. Claude wrote the plotting code, which I tested and edited. I have reviewed everything in this submission."* If you didn't use AI, just say so. If you worked with anybody else, please list their names here too.

### Notebook Requirements

Your notebook **must** run in Google Colab. To test it, press the "Run all" button, or select **Runtime > Run all** from the menu. Make sure that *all* parts of the notebook run without crashing before you submit!

Any figures should be saved as ordinary pictures in the notebook (e.g., using matplotlib). Interactive figures (e.g., from plotly) won't show up when I look at your work.

### Before You Submit

- [ ] The notebook runs from start to finish without errors in a fresh Colab session, with all of its imports and installations included, and without waiting for anybody to type
- [ ] It loads `instructions.txt` (the template already has code for this)
- [ ] It has all five conversations, all three analyses, and your reflection
- [ ] The outputs of your code are saved (I'll be looking at the saved results and figures)
- [ ] There isn't any leftover template text
- [ ] The "Live demo" section works
- [ ] The AI disclaimer is filled in, and it says who you worked with (if anyone)

---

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

## Grading Rubric (100 points)

If you meet all of the requirements, you'll earn a solid "B." To move into (potential) "A" territory, you'll need to go above and beyond, or go especially deep into one or more parts of the assignment. If you're not sure what that might look like, please ask me!

The [syllabus](https://context-lab.com/llm-course/syllabus/) has the grading scale, and it explains how the grading process works.

Your notebook is scored out of 100 points, using the categories below. That score counts for 50 of the 100 points for this assignment, and your presentation is worth the other 50. For example, if you earn 90 points for your notebook and 43 for your presentation, your grade would be 0.5 × 90 + 43 = 88. Bonus points only count if you earn at least 20 of the 25 walkthrough points. (The "Presentation" category below is about how your notebook looks and reads, not your live presentation.)

| Component | Points | Criteria |
|-|-|-|
| **Technical Implementation** | 40 | **Core ELIZA functionality (25)**: pattern matching with decomposition/reassembly (8), pre- and post-substitutions (6), synonym handling (6), and a conversation loop with greeting/quit (5)<br>**Code quality (10)**: Is your code organized and commented? Did you explain how it works?<br>**Completeness (5)**: Do all of the features work correctly? |
| **Conversation Examples and Testing** | 20 | **Diversity of tests (8)**: Did you cover all five kinds of conversation?<br>**Documentation (7)**: Are your transcripts clear, and did you analyze them?<br>**Insights (5)**: What did you notice about how the patterns behave? |
| **Analysis** | 25 | **ELIZA effect analysis (8)**: Did you look closely at the psychology of talking to ELIZA?<br>**Pattern analysis (7)**: Do you understand what the rules do, and how well they work?<br>**Modern comparison (10)**: Was your comparison fair and thorough? |
| **Reflection** | 10 | **Depth of thought (5)**: Did you engage with the questions, and give reasons for your answers?<br>**Connections (3)**: Did you link ELIZA to modern AI systems?<br>**Clarity (2)**: Is it well written and organized? |
| **Presentation** | 5 | **Organization (2)**: Is the notebook in a sensible order?<br>**Formatting (2)**: Is it easy to read?<br>**Completeness (1)**: Does it run without errors in Google Colab? |

**Bonus opportunities (+1 point each):** any of the five extensions in [Part 4](#part-4-extensions-optional-bonus). Bonus points are capped at +5.

---

## Tips for Success

### Start Small

Read Weizenbaum's paper first, since it'll help you understand why ELIZA was designed the way it was. Then look through `instructions.txt` before you write your parser. Get 2-3 patterns working before you try the full rules file, and test each piece as you go.

It also helps to play with the class demo. My [reference implementation](https://context-lab.com/llm-course/demos/eliza/) has a rule breakdown tab that shows you what happens to your message at each step, and a rule editor tab where you can change the rules.

### Vibe coding is encouraged!

It's *possible* to code everything from scratch in the time you have. However, I strongly recommend that you use a coding agent to help you implement the core components. There are some suggestions [below](#coding-tools). If you're already familiar with vibe coding, then feel free to use whatever approach you're comfortable with. If you're new to it, or if you'd like to try something different, what works well for me is:

1. Start with a **highly detailed description** of *exactly* what you want your coding agent to make. I would suggest including the assignment as a reference file. But to increase the chances of getting *working* code (and to avoid hallucinations and other quality issues), you should also explain as clearly as possible what the core algorithms are, and how the work should be approached. You don't necessarily need to know how to *code* it yourself (LLMs are fantastic at writing code), but you *do* need to know exactly what each function will do (i.e., what are the inputs, what are the outputs, and how can you convince yourself that it's working, including tricky edge cases). It helps to include examples.

2. Next, pass your description to your coding agent, and ask it to come up with a detailed **technical design document**. Review it closely, edit carefully, and iterate (with help from the coding agent, other LLMs, web searches, and your own intuitions) until you are 100% happy with the design. Ideally it should contain skeleton code and/or code snippets showing exactly how each component will be implemented.

3. Then ask your coding agent to draft a detailed **implementation plan**, using the assignment instructions and your technical design document as context. These plans can get lengthy, so you may push up against the context limits of your coding agent of choice. A nice "trick" is to break your task into smaller sub-tasks, and then use agents to do each one, so that no single agent needs to keep the full code base and plan in its context. As before, iterate until you are 100% happy with the plan. Importantly, it should include a way of verifying that everything is working correctly.

4. Then let your model "loose" on the problem and have it **draft a solution**, with all of those documents as context. It's highly likely that the first solution will be wrong in important ways: it might not run, it might not do what you asked, or you might have had a conceptual bug in your understanding that propagated to the model's solution. That's where you should turn to the verification checks from your plan. In addition to making sure those checks "pass," you should also *use it yourself*. Pretend you're me, and you're trying to stress test the implementation. Does the code behave like you expect? Does it break down in unexpected ways? Does it break down in *expected* ways? Are there any pieces that you don't understand fully?

### If Something Isn't Working

Print out which keyword, pattern, and reply your chatbot chose. Then work through the same message by hand and see where the two disagree. It also helps to try some edge cases (e.g., an empty message, a really long one, or lots of special characters), and to compare your responses to the demo's. The most common mistakes I'd look for are checking the keywords in the wrong order (higher ranks go first), forgetting that `*` can match nothing at all, and losing the captured words on the way to the reply. Captured words can stay in lowercase, but the rest of the reply should keep the capital letters from the rules file.

### Making Your Analysis Stand Out

When you tell me that something worked (or didn't), show me the example you're thinking of and then explain why it happened. I'd also love to see some tests that I wouldn't have thought of. If you got stuck, or if there's something your chatbot can't do, it's OK to say so.

### Recommended Timeline

| Day | Tasks |
|-|-|
| 1-2 | Implement the chatbot |
| 3-4 | Run your conversations, and write your analyses of the ELIZA effect and the patterns |
| 5-6 | Compare your chatbot to a modern one, and write your reflection |
| 7 | Clean up your notebook, test it in a fresh Colab session, and turn it in |

You don't need to finish each step before starting the next one. For example, your test conversations will probably turn up some bugs that you'll want to go back and fix.

---

## Using AI

You're encouraged to use ChatGPT, Claude, or Copilot to:
- Help you write and debug code
- Draft and improve your design document and implementation plan (see [the tips above](#vibe-coding-is-encouraged))

You must:
- Understand every line of code you submit
- Write your own explanations, analyses, and reflections, in your own words and without using AI
- Cite any significant code snippets that you adapt from other sources
- Tell me what AI did, in your [AI disclaimer](#ai-disclaimer-statement)

That second rule covers everything that you write in Part 2 (your notes on the conversations, and the three analyses) and all of Part 3. You also can't use AI to come up with your conversation examples in Part 2, so please think of those yourself. (The modern chatbot's replies in your comparison are fine, of course!)

You're also welcome to discuss concepts and approaches with your classmates, search for online tutorials and ELIZA resources, and ask questions in class, in office hours, or on Discord.

The [syllabus](https://context-lab.com/llm-course/syllabus/) has the full AI policy, including what happens if somebody doesn't follow it.

---

## Resources

### Key Libraries
- [Python string methods](https://docs.python.org/3/library/stdtypes.html#string-methods) (you'll use these a lot)
- [Python re module](https://docs.python.org/3/library/re.html) and the [RegexOne tutorial](https://regexone.com/) (regular expressions, for the bonus extensions)

### Papers
- Weizenbaum (1966). [ELIZA: A Computer Program For the Study of Natural Language Communication Between Man and Machine](https://web.stanford.edu/class/cs124/p36-weizenabaum.pdf) (**read this first!** It explains the design, and how the rules work)
- Fedorenko et al. (2024) on [language and thought](https://www.nature.com/articles/s41586-024-07522-w) (course reading)
- Lupyan et al. (2020), also on [language and thought](https://doi.org/10.1016/j.tics.2020.08.005) (course reading)

### Coding Tools
- [Google Colab](https://colab.research.google.com/) (write and run code on Google's computers, without any setup)
- [Dartmouth GenAI](https://chat.dartmouth.edu/) (free access to LLMs that can help with coding; you'll need a Dartmouth NetID)
- [OpenCode](https://opencode.ai/) (command line interface for vibe coding; it supports many providers and models, including local ones). I'd suggest the [oh-my-opencode](https://github.com/code-yeongyu/oh-my-opencode) plugin.
- [LM Studio](https://lmstudio.ai/) (run open models on your own computer). Depending on your machine's power, try [gpt-oss](https://lmstudio.ai/models/gpt-oss).
- [Antigravity](https://antigravity.google/) (a code development environment that's designed for working with AI agents)

### Chatbots to Compare
- [Our ELIZA demo](https://context-lab.com/llm-course/demos/eliza/) (helpful for seeing how your chatbot should behave)
- [ChatGPT](https://chat.openai.com) and [Claude](https://claude.ai)
- [Replika](https://replika.com/) (a modern "therapeutic" chatbot)
- [Evergreen](https://evergreenai.dartmouth.edu/) (Dartmouth's version of AI-powered therapy!)

### Going Deeper (Optional)
- [Slides from Weeks 1–2](https://context-lab.com/llm-course/#week1) (pattern matching and ELIZA)
- Weizenbaum (1976). [Computer Power and Human Reason](https://en.wikipedia.org/wiki/Computer_Power_and_Human_Reason) (his later thoughts on ELIZA and AI ethics, which are relevant to your reflection)
- Hofstadter (1995). [Fluid Concepts and Creative Analogies](https://en.wikipedia.org/wiki/Fluid_Concepts_and_Creative_Analogies) (see the chapter on the copycat program, and understanding versus simulation)
- Turkle (2011). [Alone Together](https://link.springer.com/article/10.1007/s10615-014-0511-4) (a review of the book, which is about our emotional connections with computers)
- Searle (1980). [Minds, Brains, and Programs](http://www.cse.buffalo.edu/~rapaport/Papers/Papers.by.Others/Searle/searle80-MindsBrainsProgs-BBS.pdf) (the Chinese Room argument)
- Turing (1950). [Computing Machinery and Intelligence](https://ebiquity.umbc.edu/get/a/publication/1389.pdf) (the original Turing Test)
- Bender & Koller (2020). [Climbing towards NLU: On Meaning, Form, and Understanding in the Age of Data](https://aclanthology.org/2020.acl-main.463.pdf)

---

## Questions?

This page, Weizenbaum's paper, and the slides from Weeks 1–2 are good places to start. If you're still stuck, please post your question on our course Discord, come to my office hours, or send me an email. Have fun with this one!
