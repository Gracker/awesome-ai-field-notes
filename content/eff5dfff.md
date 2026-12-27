---
id: eff5dfff
title: "Endings and Beginnings"
url: https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/
category: industry
quality_score: 4
source_platform: lucumr.pocoo.org
source_author: Armin Ronacher
original_date: 2026-12-27
added_date: 2026-12-27
language: both
---
# Endings and Beginnings

> Source: https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/
> Author: Armin Ronacher
> Date: 2026-12-27

## Summary (EN)

Armin Ronacher's 2026 year-in-review. He admits his early-2026 judgment that model capabilities had plateaued was wrong: humans are exiting the execution loop and the bottleneck has shifted to system efficiency. Languages and code produced for agents are increasingly unreadable for humans; instead of opting out, he chooses to bring his open-source community into this change. The post walks through concrete evolutions in tooling, workflows, and community collaboration over the year.

## Summary (ZH)

Armin Ronacher 发布 2026 年终回顾：承认年初判断模型能力已到顶是错的；人类正在退出执行循环，瓶颈转向系统效率；agent 生成的语言与代码越来越不适合人阅读，他选择带开源社区一起进入这场变化而不是退出；文章回顾这一年工具链，工作流与社区协作的具体演变，对理解 coding agent 时代开源维护者的处境很有参考价值。

## Original text (vault snapshot excerpt)

# Endings and Beginnings

written on December 27, 2026

Looking back at this year, I was very wrong. In January I was convinced that models had peaked and that we had already seen most of the change they would bring to software engineering.

It felt this way because the way we wrote software throughout most of 2026 was more or less the same and the code we produced looked similar too. But the shift in capabilities of the models has fundamentally changed my view of the world. If I look at what models do today versus what they did a year ago, it's clear that profound changes are happening to our industry.

## New Bottlenecks

At the beginning of the year [I wrote about](https://lucumr.pocoo.org/2026/2/13/the-final-bottleneck/) how humans are now the bottleneck. I'm ending the year realizing that's no longer true, because we are increasingly [leaving the loop](https://lucumr.pocoo.org/2026/6/23/the-coming-loop/). What holds us back now are our inefficient systems. I cannot tell you how many times I entered a room in the last two months and heard MacBooks with their fans spinning. And compared to some of my peers we're living in the past here, because more and more software engineers are moving off their local machines towards doing development in ephemeral boxes in the cloud where you can't hear the fan. But the problem is the same there: it takes us minutes to verify instead of milliseconds where we want to land.

There is now a push to not just make [languages that are more efficient for agents](https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/), but also to create programming environments that are just fundamentally faster to iterate on.

And yes, those languages themselves are built at such speeds that it challenges human comprehension. [Blood](https://blood-lang.org/) is 1.5 million lines of code and was written in two months. And yet it makes no sense to dismiss it as slop. It's shockingly impressive for something produced this quickly, and it won't be the last programming language shipped this way.

## Looking At Code

More and more I'm skipping the last pieces that remind me of traditional software engineering. Why are we still looking at code? The path we're on will ask very different questions, and very soon. The entire concept of a programming language that is to be consumed by a human programmer already looks archaic. We're testing the waters of formal verification right in our runtimes and languages that do away with syntax and source code entirely.

We are looking for ways to do the least amount of work as we iterate with the highest amount of compile time verification. On that path, we're going to throw all the things overboard that we once held dear and important. It's not just that languages will release without documentation for humans, we will also ship them with tooling that is just made for agents. You can already see quite a bit of this with the new agentic languages that people are working on. Their compiler output is minimal and largely human unreadable but perfect for an agent to work with.

What follows from this is uncomfortable. None of this recent development was intentionally made to exclude anyone, but it will by necessity. These languages are no longer meant for us humans. The documentation, to the degree that it exists, is now frequently hill climbed to be efficient for agents rather than people, with exactly the results that you expect: terse and unreadable. And with that, they shut out anyone not willing or able to use agents.

## Bringing My Friends Along

As engineering moves in this direction, some people will not come along. For most of the people I know, that is not a question of ability or even of money. It's a choice, and often a principled one.

Some of them that haven't made the move yet will leave the industry rather than adopt these tools, and I understand why. The argument about whether this technology works is settled as the evidence is overwhelming. The conversation even by skeptics has moved on to whether we should be using it for moral or ethical reasons or what it does to their communities or their sanity. Those concerns are all real, and there are many of them.

The moral and societal challenges bother me too and I think we need to take them seriously. Yet the world will not pause until we have them figured out.

Which is another reason why this moment is the hardest part of the transition. We're crossing an event horizon. There are now projects that are entirely made with agents and are impenetrable to people who do not use those tools. In some cases the developers that created those projects don't even know how to contribute to their own code bases without the help of agents, as script runners, makefiles and build setups are no longer maintained or might not even exist.

Many of the people I worked with, learned from and spent time with have made the opposite choice. To many of my former colleagues I have lost the plot, and some of what I'm writing will look silly to them. I'm writing it anyway, because this technology is about to have a painful impact on the communities I call my home. It does not matter if it's Python, Rust or JavaScript, all of them will be affected.

Take Rust. People, including myself, have complained about the performance of rustc since the very beginning. I know for a fact that today most of that could be fixed in very little time with agents alone. I know it, because people do it. But the Rust project cannot and does not want to be run the way Blood is run. It is built on extensive code review, consensus building through the RFC process and the people working on the language feel a level of responsibility for the code they maintain that would be hard to do with agents at speed. Neither the project nor its community is ready to make that switch. It's understandable, but it also puts the project into a tricky situation and it won't be able to avoid dealing with what's happening to it forever.

## No Going Back

Today you can take a pre-existing project and have an agent clone it. And you won't just end up with a copy, but with a better version of it. It can be made faster, it can be made to be exactly what you want and it can be made in a way that sidesteps some of the legacy cruft that the original software project had to deal with.

What is going to unfold is both exciting and deeply disturbing because it will question our very existence not just as programmers, but also as humans. Just in the last three months, while doing other work for Earendil, I built a new implementation of both Python and [JavaScript](https://github.com/earendil-works/djs). I designed several programming languages. I replaced the firmware of my router with a custom one. I made a handful of 3D games with my kids and a platform independent [implementation of AirPlay](https://github.com/mitsuhiko/tvpipe) for Jackbox-style games, and [a whole collection of games for it](https://tvpipe.party/games/). I got Linux running on an old iPhone and wrote my own operating system. I made an agent deployed to a hacked up CarPlay adapter I bought from China. I am now seriously playing with agentic programming languages over Rust, I am routinely using "vibecoded" replacement software for other things I used to pay a lot of money for including Photoshop and Premiere.

And yet, if you ask me what I have accomplished this year that has really moved the needle, it's the time I put into [Pi](https://pi.dev/cli) and [Roam](https://pi.dev/roam). Not because I'm not proud of the other things I created, but because there is not much of an audience for them. We can now all create software that is better than anything else we have built before, in record time, but since everyone can do it, it hardly impresses. Most of what I made I did not even put on GitHub anymore.

I'm in countless chats where friends and colleagues send me their latest vibecoded things. Individually they are remarkable, but I rarely care about them. That's where we are.

When it takes you a weekend to build an impressive 3D game, then there is very little impressive about it. Knowing that someone might have produced the same thing in two years of work by hand also loses its weight, because it looks just the same as some vibecoded project. When [Tiny Glade](https://en.wikipedia.org/wiki/Tiny_Glade) came out I was blown away by it. I have since seen so many clones, many of which look way better, scroll past my feed. It's impossible to judge these things by the human creative energy that went into them, because you cannot tell any more.

Once you accept that conundrum, the questions change. What happens to human collaboration, what happens to quality: those questions don't go away, but the people who have gone all in are working out their own answers from their own experience. And because they are no longer debating whether, they are exploring genuinely new terrain. And they are having fun!

## The Music Has Stopped

In a way I like thinking about the scene in Margin Call in which Jeremy Irons says "So, now that we know the music has stopped, what can we do about it?" There is a lot of power in recognizing the reality of a situation and working with it. Mourning how we used to do things is natural, but it will not change where we are going.

We're living in times of dramatic and quick change and it has major consequences everywhere. This affects us all and instead of trying to resist it, we need to find ways to be an agent of change and steer it in the right direction. There is a version of the future where Open Source will die a sorry death, destroyed by this newfound abundance of generated code. A future in which mortal wounds were inflicted on communities by avalanches of low quality code.

But there is also a path to even better creations. Far more ambitious projects than we ever attempted because we were just not able to. If we push the right way we end up using better operating systems. Open Source drivers for even the most obscure hardware. More secure and more user friendly software. It's a future we can have! But it's one that will again require human collaboration and people being open to the idea of doing things together and not alone. Software might no longer be just for the western world with most of it untranslated and made accessible to others. Software might finally also be enjoyable for people working in niche professions.

Now this does not move us past the moral problems, and it does not move us past the fundamental challenges of access. This technology is sadly heavily skewed towards rich westerners who can dish out 200 USD a month to get access to this token millionaire game. But those of us who have the means should be working hard towards building out a future that truly democratizes that through a combination of Open Weight models, pushing down the token prices quickly and by ensuring that laws and regulations are put in place to protect the commons and not to destroy them.

The fight of the Open Source and Free Software communities for freely available software under liberal licenses was an important one. And we won it. Now our view has to shift to a dramatically different environment where large language models are trained on information in the open, but the doors are being closed behind the companies that came first.

Many of our communities see this change as a threat to their existence, and they are not wrong about the risks. But much of what is happening is also aligned with the values we fought for in the first place.

And precisely because there are moral challenges and because we might see a complete reconfiguration of labor I wish many of the people who are currently opting out of that conversation were part of it.

## Machines of Power

The people training these models believe they are going to be so powerful that you and I cannot be trusted with them. That they need to be guarded and protected and that, in the hands of the wrong people, 
