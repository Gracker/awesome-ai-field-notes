# Lenny's Podcast: Coding is solved, now what do we do?

- **原文链接**: https://simonwillison.net/2026/Nov/29/lennys-podcast
- **作者**: Simon Willison
- **日期**: 2026-11-29
- **分类**: coding
- **来源类型**: article
- **标签**: podcast, ai-coding, software-engineering, career
- **质量评分**: 3/5
- **抓取时间**: 2026-12-03T23:46:51+08:00

---

## 中文导读

Simon Willison第二次上Lenny Rachitsky播客，谈编码agent普及后软件工程的变化他的回答分成两半：判断能做什么，什么值得做，取舍和性能安全仍是工程师责任，褪色的只有坐下来把代码敲出来这一项，而那恰是很多人最喜欢的部分他判断agent唯一没有的是能动性：想清楚想改变什么并把事情推动起来，这仍是人类特质，人类适应能力强也是他不太害怕的原因他确认50%工程师用AI写95%代码的预测在他能观察到的工程师里已经成立；章节里值得听的有默认护城河没了，OpenAI意外攻破Hugging Face，以及那次没发生的挑战者号事故就是提示注入

## 为什么值得关注

Willison再上Lenny播客：判断仍是工程师责任，agent只缺能动性，50%工程师AI写95%代码已成立

---

## 证据来源

- AK-RSS source 副本: OpenClaw定时任务/AK-RSS-Digest（89源精选）/source/2026-12-03-07-willison-lenny-coding-solved.md

---

# Lenny’s Podcast: Coding is solved
> 作者: Simon Willison
> 原文链接: https://simonwillison.net/2026/Nov/29/lennys-podcast/

---

## Lenny’s Podcast: Coding is solved—now what do we do?

29th November 2026

I made [my second appearance](https://www.lennysnewsletter.com/p/coding-is-solvednow-what-do-we-do) on Lenny Rachitsky’s podcast this morning (recorded on the 16th of November), a follow-up to [our conversation back in April](https://simonwillison.net/2026/Apr/2/lennys-podcast/). We talked about what has changed in software engineering over the past twelve months thanks to widespread adoption of coding agents.

At one point Lenny asked me if I think we will continue to need experienced engineers, and I said:

> There are so many skills here around understanding what’s possible to build, what’s a good idea to build, what are the trade-offs in these things that we decide to go ahead and build? What are the characteristics that matter? How do you make sure it’s performant and secure and all of these things. These are all responsibilities of engineers. The only one that’s sort of fading away is the ability to sit down and type out the code. And typing out the code is something which a lot of people really enjoy, that was their favorite parts of the job. \[...\]
>
> But the fact that I have those engineering skills is the reason I can operate these things so fast. I have trouble imagining a future in which somebody who’s not technically engaged with what’s going on, who isn’t a specialist, is conjuring up software that’s not just good for personal use but good for other people to use as well.

And on fears of AI takeover (at [1:04:49](https://www.youtube.com/watch?v=izuAcwXLDso&t=3889s):

> The one thing I don’t think agents have is agency. That I still think is a uniquely human trait, where you think about your position in the world and what you want to change about the world, and why you want to change it, and you go and you get things going, you make things happen.
>
> And human agency is also the reason I’m not so scared about terrifying AI takeovers, because humans adapt. As a species, we are very, very good at adapting to what is going on.
>
> If AI stuff gets super scary, I think I trust human beings, both the ones who are directly involved in labs and just general society, to react to that in a way that counteracts the bad things that are happening.
>
> That’s a very optimistic take on all of this. But I do think it’s important to remember that **stuff does not just happen to people, people happen to everything else**.

We covered a whole lot of ground in the episode. Here’s [the YouTube version](https://www.youtube.com/watch?v=izuAcwXLDso):

Play: Coding is solved: Now what do we do?

Here’s a Claude-assisted index of other interesting topics we covered:

-   [7:17](https://www.youtube.com/watch?v=izuAcwXLDso&t=437s) AI mania
-   [11:00](https://www.youtube.com/watch?v=izuAcwXLDso&t=660s) The game that got fun overnight
-   [14:33](https://www.youtube.com/watch?v=izuAcwXLDso&t=873s) Maybe robots don’t need world models
-   [17:15](https://www.youtube.com/watch?v=izuAcwXLDso&t=1035s) Finding the beep in the box
-   [22:38](https://www.youtube.com/watch?v=izuAcwXLDso&t=1358s) Advice for building a game: Three.js, mobile-friendly, and Robot Love
-   [28:14](https://www.youtube.com/watch?v=izuAcwXLDso&t=1694s) The default moat is gone
-   [34:18](https://www.youtube.com/watch?v=izuAcwXLDso&t=2058s) Deep Blue: it doesn’t get easier, you just get faster
-   [37:10](https://www.youtube.com/watch?v=izuAcwXLDso&t=2230s) The job is management now
-   [40:26](https://www.youtube.com/watch?v=izuAcwXLDso&t=2426s) Has any career been upended this quickly?
-   [42:19](https://www.youtube.com/watch?v=izuAcwXLDso&t=2539s) Mathematicians are having it worse
-   [44:33](https://www.youtube.com/watch?v=izuAcwXLDso&t=2673s) OpenAI accidentally hacking Hugging Face
-   [49:25](https://www.youtube.com/watch?v=izuAcwXLDso&t=2965s) The million fridges problem
-   [52:59](https://www.youtube.com/watch?v=izuAcwXLDso&t=3179s) The Challenger disaster that didn’t happen: prompt injection
-   [57:58](https://www.youtube.com/watch?v=izuAcwXLDso&t=3478s) Predictions for 2027: speed
-   [1:01:09](https://www.youtube.com/watch?v=izuAcwXLDso&t=3669s) Recursive self-improvement is already happening
-   [1:04:49](https://www.youtube.com/watch?v=izuAcwXLDso&t=3889s) Agents don’t have agency
-   [1:06:32](https://www.youtube.com/watch?v=izuAcwXLDso&t=3992s) Prediction check: 50% of engineers writing 95% of their code with AI (we’re there, at least among the engineers I can observe)
-   [1:08:19](https://www.youtube.com/watch?v=izuAcwXLDso&t=4099s) Prediction check: mid-career engineers in the most trouble (not sure, it may be juniors instead)
-   [1:10:08](https://www.youtube.com/watch?v=izuAcwXLDso&t=4208s) Prediction check: kākāpō will have an outstanding breeding season (spectacular)

Posted [29th November 2026](https://simonwillison.net/2026/Nov/29/) at 11:58 pm · Follow me on [Mastodon](https://fedi.simonwillison.net/@simon), [Bluesky](https://bsky.app/profile/simonwillison.net), [Twitter](https://twitter.com/simonw) or [subscribe to my newsletter](https://simonwillison.net/about/#subscribe)
