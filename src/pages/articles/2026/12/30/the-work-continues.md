---
title: The Work Continues
keywords: ai, ai bubble, dot-com, railway mania, ai winter, software engineering, roles, responsibility, values, career
description: |
  The AI bubble will burst, the way railways and dot-coms did before it. The tools will stay, the job titles will be reshuffled, and the reasons the work is worth doing will be the same as they were.
tags: ai, software engineering, history, opinion
image: /og/the-work-continues.png
---

The bubble will burst.

I don't know when, and I'd be suspicious of anyone who told you they did. I also use these tools every day, and most of the code I shipped this year was written with them. I can hold both thoughts without much trouble, because "this technology is real" and "the money around it has lost its mind" have been true at the same time before.

What interests me more is the morning after. People will still need software that works, and someone will still have to build it and answer for it.

### It Has Happened Before

In 1846, at the height of what came to be called Railway Mania, the British Parliament passed more than 260 Acts for new railways in a single year. Ordinary families bought in on a ten percent deposit. Then the bill for the rest came due, share prices collapsed, and a lot of those families lost their savings. About a third of the authorised railways were never built.

The rest were. People rode those trains for generations, most of them with no idea that the company that laid the track had ruined its shareholders.

On 10 March 2000 the Nasdaq peaked at just over 5,000. By October 2002 it had lost 78% of its value. Pets.com went from its stock market debut to shutting down within the same year. Telecom companies had buried so much fibre that most of it sat unused for years afterwards. But nobody unplugged the web. The idea of buying groceries online, which had bankrupted Webvan in 2001, turned out to be a perfectly good idea with terrible timing.

AI has its own version, more than once. At the field's annual conference in 1984, researchers who had lived through the funding cuts of the seventies held a panel called _The Dark Ages of AI_, worried that expectations had run too far ahead of what they could deliver. About three years later the market for specialised Lisp machines collapsed. "AI" became a phrase you kept out of your grant proposal. The research went on anyway, often under other names.

The pattern is easy to summarise. The price was wrong, the timing was wrong, and the thing itself was useful.

Ada Lovelace saw it coming before any of them. In 1843, three years before the railway frenzy peaked, she published her notes on Charles Babbage's Analytical Engine, a general-purpose computer that was designed but never built. In among the mathematics, she stopped to warn her readers about hype:

> In considering any new subject, there is frequently a tendency, first, to _overrate_ what we find to be already interesting or remarkable; and, secondly, by a sort of natural reaction, to _undervalue_ the true state of the case, when we do discover that our notions have surpassed those that were really tenable.

We're somewhere in the first half of that sentence. The second half is what a burst feels like, and it's just as wrong. She had it right on both counts: the engine couldn't do everything people might imagine, and it was still one of the most important ideas of her century.

### What This One Might Leave Behind

I don't want to lean on the comparison too comfortably. A railway cutting is still there after a hundred and fifty years, and fibre in the ground will wait patiently for someone to light it. A data centre full of GPUs ages a lot faster than that. People are arguing right now about whether those chips stay useful for three years or six, and either way it isn't a century.

Bursting also isn't a tidy correction that happens to a chart. People lose jobs they were good at. Teams disappear halfway through something that mattered. Customers log in one morning to a farewell notice and an export button, if they're lucky. "The technology survived" is no comfort to someone whose rent depended on the company.

Some tools we rely on today will vanish, and others will get more expensive once nobody is subsidising them. But the knowledge of how to build these models won't be forgotten, and the ones that can already run on hardware you own will keep running. Nor will we forget what it's like to describe a program and watch it appear. I can't picture us going back to typing all of it by hand, any more than we gave up on online shopping in 2002.

So both things will be true again: a lot of companies gone, and the way we work permanently changed.

### The Job Called Computer

If you want to see what it looks like when a technology takes over a job, "computer" used to be one. It was a person, usually a woman, who did calculations by hand for a living.

Dorothy Vaughan led a group of them at Langley, the aeronautics laboratory that later became part of NASA. Hers was the segregated West Area Computing unit, made up of Black women mathematicians. When electronic machines arrived to do the arithmetic, she could see where it was heading. She taught herself FORTRAN, and then she taught her colleagues.

Katherine Johnson had worked in that same group. In 1962, before John Glenn's flight around the Earth, the orbital equations had been programmed into an electronic computer. Glenn wanted Johnson to run the same numbers by hand first. If she said they were good, he was ready to go.

If this sounds familiar, you may have seen _Hidden Figures_, the 2016 film based on Margot Lee Shetterly's book. It took more than fifty years for most of us to learn their names.

The job title disappeared. Nobody gets hired as a computer today. But look at what those two women were actually doing: one made sure the people around her weren't left behind, and the other made sure the answer was right, because somebody's life was riding on it. Neither of those went away with the slide rule.

### Titles Are Temporary

Our own industry goes through titles even faster. There used to be webmasters, one person who did the design, the server, the copy and the guestbook. We split that into a dozen specialities, and now one person with an agent can cover several of them again. System administrators became DevOps engineers, then platform engineers. Testing has been a separate department, then everybody's job, then a pipeline.

I've seen a small version of it up close. I spent seven years on [one product](/now), and the job I had at the end of it had very little in common with the job I had at the start. The company around it changed, and so did my title and most of what filled my calendar. Lately, even the part that was still programming stopped looking like programming, which I wrote about in [Above and Below the Code](/articles/above-and-below-the-code).

I expect the next few years to do that to everyone. Who writes the specification, who reviews the change, who gets called when it breaks, whether "frontend" is still a thing a person can be: all of that is up for renegotiation. Some of it will be settled badly, by people in a hurry, and have to be settled again.

It would be a mistake to tie your sense of worth to any particular arrangement of it. For most of my career the thing I was paid for was typing code, so I say that with some sympathy.

### What Stays

When I strip out everything that has changed, or is about to, what's left is the reason I do this at all: to build something useful, that solves a real problem for the people who have it. I called that [technology for the people](/articles/technology-for-the-people) a few months ago. It was true before any of these tools existed, and no crash is going to make it less true.

The rest follows from that. If the point is to be useful to people, a few things come with it, whatever the job is called that year.

**Care about the person on the other end.** Somebody is going to use this, often because they have no choice. Whether it treats them well depends on whether anyone building it was thinking about them.

**Tell the truth about what it does.** Say what works, what doesn't, and what you haven't checked. This gets harder in a boom, when every demo is a revolution and "we don't know yet" sounds like weakness. It's also why people will still believe you afterwards.

**Own what you ship.** "The model wrote it" is no more of an answer than "the compiler did it" or "I copied it from Stack Overflow". If your name is on the change, then so is the outage. An agent can do the work, but it can't be the one who is sorry.

**Leave it so the next person can carry on.** Somebody will inherit this, perhaps after a layoff, perhaps with none of the original team around to ask. Write down why. Keep the data in a shape that can outlive the vendor.

**Keep learning, and bring people with you.** Vaughan did both. The second half is the one we tend to skip.

There's nothing about AI in that list, and nothing about software either. A good carpenter or a good nurse would recognise most of it.

### Monday

These values are also fairly practical advice for getting through a crash. When the money dries up, the questions get simple. Does this help anyone? Does it work? Can we afford to run it? Teams that were asking all along will have answers. Teams that were building for the next funding round will have to start from the beginning.

So I'm not waiting for the burst, and I'm not rooting for it. I'll use the tools while they're good and try not to build anything that only makes sense while they're cheap. If my favourite one shuts down, I'll be annoyed for a week and then find another way to do the job.

Some Monday, probably not a convenient one, the headlines will say it's over. There will be a round of people explaining that they saw it coming, and another round explaining that it was all worthless from the start, which is Lovelace's second tendency arriving on schedule. And somewhere a clerk will open a form that doesn't work, with a queue of people waiting on the other side of the desk.

That form will need fixing. I'd like to be one of the people who fix it.
