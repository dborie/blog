---
title: Knowing is not reasoning
date: 2026-12-28
card: card.svg
description: We call intelligence the ability to solve problems. There are two ways to solve one, and today's AI is far better at one of them. A Rubik's Cube shows the gap.
---

We often define intelligence as the ability to solve problems. There are two ways to get there.

## Logic or knowledge

The first one is logic. You start from what you have in front of you, and logic gives you an idea of how the problem could be solved. Then you test that idea. You try it, you look at the result, and when it doesn't work you use what you learned to come up with a better one. You guide the [empirical method](https://en.wikipedia.org/wiki/Empirical_research) like this until the problem is solved.

The second one is knowledge. Somebody already solved that problem and you learned how they did it, so all you have to do is repeat it.

![A brain cut in two halves, the left one full of tools, the right one open like a library](brain-logic-knowledge-ink.png)

These are two different approaches, but the line between them isn't absolute. Even when nobody gave us the solution, we never start from nothing. We know how to count, we know that an object falls when we let go of it, and we know that a door that doesn't open when we push may open when we pull. All of this is knowledge too. It's so general that none of it solves a problem alone, and logic is what lets us combine it until the problem is solved.\
The opposite case exists too, and knowledge is sometimes all we need. When someone asks us 7 × 8, we don't calculate anything, because we learned at school that it makes 56. This works because the problem is tiny. As soon as a problem gets a little bigger, what we know looks more like a method than like an answer. For the longest side of a right triangle we remember the Pythagorean theorem, and we still have to put our own numbers in it. A really big problem almost never comes with a ready-made solution. What we know only covers parts of it, and logic has to connect them.

## From the outside, both look the same

Seen from the outside, it's hard to tell which of the two a person is using.

Psychologists call this the [fundamental attribution error](https://en.wikipedia.org/wiki/Fundamental_attribution_error). When we judge someone, we tend to explain what they do by who they are and to forget the situation they are in.\
In France it has a nickname, the Julien Lepers effect, after the man who hosted the country's best-known quiz show for almost thirty years. On screen he knew the answer to every question he asked, and that was enough for him to look smarter than the contestants. He was of course reading it from the card in his hand. He hadn't read the answer to the next question yet, and he had probably forgotten the previous one already.

![Caricature of Julien Lepers holding up a card with a question mark](julien-lepers-ink.png)

Authors rely on the same effect when they write a smart character, because it's much easier for them. To show a character solving a problem with logic, the author has to be able to solve it too. To show a character who knows things, a bit of research is enough.\
Dr. House is written that way. Most episodes end when he remembers a rare disease that nobody else on his team knew about.

![Caricature of Dr. House leaning on his cane](dr-house-ink.png)

## AI is smart through knowledge

Language models are impressive, and almost all of it comes from knowledge. They have read far more than any of us could read in a lifetime. As long as a problem looks like something they have already seen, they do very well. That covers a huge number of problems, because most of what we ask them has already been solved and written down by someone.

## It is much weaker at logic

As soon as a model has to build the solution itself, it gets much worse.

The most famous benchmark on this subject is [ARC-AGI](https://arcprize.org/arc-agi). Its puzzles are designed so that having seen a lot of things doesn't help. The latest version, ARC-AGI-3, is made of small games that come without any instructions. A person usually understands how they work after a few tries.\
When this version came out in spring 2026, the best models scored less than 1%. In December 2026 the best one is at [86.6%](https://arcprize.org/leaderboard), and that run cost several thousand dollars. The two previous versions had the same story, with models starting close to zero on puzzles that people found easy.

![Sketch of the best AI score on the three versions of ARC-AGI over time, with people at the top](arc-agi-progress.svg)

Before getting excited about that curve, we have to remember what it measures. These puzzles are very simple, and a child can solve them without any training, and without any fine-tuning either. It took the biggest models years and thousands of dollars per test to get close to that level.

So the biggest models are getting better at logic, but it takes them a long time and a lot of money. The models most of us can run are still very far from that.

## We trust it anyway

And yet we trust these models a lot. The same bias is at work here, and something else comes on top of it. A language model imitates a human being very well, and that triggers our [anthropomorphism](https://en.wikipedia.org/wiki/Anthropomorphism). It talks like a person and it seems to know a lot, so we treat it like a smart person.

Knowing all this doesn't protect us much. What we do today looks a lot like taking Julien, putting him in a very good harness with tools and instructions, and hoping that it will make him brilliant.\
Then we hand him tasks that really need reasoning, like designing the architecture of a piece of software or making a decision with serious consequences.

The model we trust this way has a lot of knowledge and very little logic to check it with. This is not the well-known problem of the model that doesn't know something and makes it up. In this case the model believes it knows. It sees a problem, it remembers a solution to a problem that looks like it, and it can't tell that this solution doesn't fit. Writing in an instruction file that it should ask when it doesn't know changes nothing here, because as far as the model can tell, it does know.\
It then presents the result with complete confidence, and that confidence makes us trust it even more.

## Where a model gets its knowledge

Since these models are smart mostly thanks to what they know, the most useful thing we can do is to give them the right knowledge. A model can only get it from two places, its training and its context.

Training is everything the model read before we got it. What is left of it is approximate.\
I asked every model I run on my own machine to explain how to solve a Rubik's Cube. The usual method is all over the internet, so they all knew more or less how it goes. Not one of them was able to write the complete method. The best answer contained [28 of the 40 points](/benchmarks/rubiks-method/) of the instructions I use, and almost every answer had mistakes in it.

![A shuffled Rubik's Cube drawn in black and white, with patterns in place of colours](rubiks-cube.svg)

The context is everything the model can read while it works. A lot of things with different names end up there, like instruction files such as [AGENTS.md](https://agents.md/), [skills](https://agentskills.io/), tools connected through [MCP](https://modelcontextprotocol.io/) or documents found by a search.\
Some of them are loaded as soon as the conversation starts and others only when the model needs them. In both cases the result is the same, which is that the model knows something because it's written in its context.

## We can only act on the context

We can't change much about training. Adding knowledge to a trained model is difficult and the result isn't very stable. If we want a model to be smarter on our problem, we have to do it with the context.

Unfortunately the context has its limits too. Its size is not really the problem anymore. Recent models, including the small ones I run on my own machine, can find a piece of information even when it's buried in a context of a million tokens.\
What they struggle with is applying instructions. The longer the instructions are, the harder it is for a model to follow them to the letter. The instructions to solve a Rubik's Cube are short, and most models follow them rather well. Instructions as rich as the ones you need to win a game of chess are much harder for them.\
This means we have to choose what we put in the context and keep only what is really useful.

## What it looks like with a Rubik's Cube

I ran a small experiment on this, mostly with the models I have on my machine, and also with the Claude models, which run online. Each Claude session started from nothing. It couldn't search the web or run code, and the only tools it had were the ones of the test.\
Each model gets a shuffled [Rubik's Cube](/benchmarks/rubiks-cube/) and two tools, one to look at it and one to turn a face. There are two versions of the test. In the first one the model also gets instructions explaining step by step how to solve a cube. In the second one it only knows what the goal is.

When the instructions are in the context, most models solve the cube. On my machine it worked 79 times out of 95, and the fastest run took 17 seconds. Most of the failures come from a single family of models, which solved 1 cube out of 12.

[[bench:cube-with]]

Without the instructions, the same local models solved it 13 times out of 39. Some of them didn't solve a single cube anymore. The Claude models are the exception, since they solved almost all of their cubes both ways.

[[bench:cube-with-without]]

The local models that succeed without instructions don't find a new way of solving a cube. In their reasoning they talk about the usual method and try to apply what they remember of it. Since they only remember parts of it, they have to fill the gaps themselves. The logic that is supposed to guide the empirical method is mostly missing, so what they do looks a lot like brute force. They try a lot, with little idea of what each try should achieve, and they undo much of what they did.\
A local model following the instructions turns about 150 faces to solve a cube. One that succeeds without them turns between 200 and more than 2,700. One of them [solved the cube after 2,758 turns](/benchmarks/rubiks-cube/replay/?run=without-mistral5-low-dropped), when 18 were enough from where it started. Another one [needed 1 hour and 19 minutes](/benchmarks/rubiks-cube/replay/?run=without-deepseek41-none).\
The Claude models behave differently. Three of the four solve the cube without the instructions in fewer than 120 turns. When I asked them to write the method from memory, the best answer had [39 of its 40 points](/benchmarks/rubiks-method/). They know the method much better. The instructions still save them a lot of work, since with them they write several times fewer tokens to solve the same cube.

Some runs ended in a funny way. One model had the instructions in its context. It turned 39 faces in less than two minutes and announced that the cube was solved, while almost nothing was in place.

[[bench:cube-end with-method-gemma31-on-dropped 2]]

Another one stopped by itself and explained honestly why it was giving up.

[[bench:cube-end without-flash-next-medium-kept 1]]

A third one turned almost 2,000 faces and concluded that the tools were the problem.

[[bench:cube-end without-mistral5-low-kept 3]]

## This isn't a ranking

I'm not trying to rank these models. Most of them are small and were heavily compressed to fit on a single machine, and the experiment itself is small, so it doesn't say much about what each of them is worth.

What interests me is to compare how the knowledge given to a model changes its results. It tells me how much I can improve the intelligence a model appears to have, only by giving it knowledge.

## What this means for us

For now, logic is still hard for language models. The best ones are only just reaching the level of a child on simple puzzles, and at a high price. Most of the intelligence we see in them comes from what they know.

So if we want a model to be smart on our problem, we have to be very careful about the knowledge we give it, and this part is our job. We have to understand the problem well enough to identify it correctly, and then provide the knowledge that solves it.\
This is why these models, as impressive as they are, still need a real human to be used well. Left on their own, they may reach wrong conclusions and present them with great confidence. And since we trust them, we tend to accept those conclusions.
