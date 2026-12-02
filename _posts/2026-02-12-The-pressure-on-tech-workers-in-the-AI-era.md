---
layout: post
title: The pressure on tech workers in the AI era
last_modified_at: 2026-12-02
---

# The pressure on tech workers in the AI era

## Executive summary

- **Expectations are miscalibrated.** The productivity gain from AI is real but modest. The costs land on review, lost understanding, and production incidents, not on the line item that was promised.
- **Short term and long term point in different directions.** AI speeds up the first draft; the rework and review costs arrive later.
- **The last 20% still takes 80% of the time.** Prototypes and changes are cheap to create with AI, but handling edge cases and productionising the code is where the real work remains.
- **Skills erode across the company.** As more people rely on AI under delivery pressure, more thinking is outsourced. The company loses the shared understanding it needs to evaluate, maintain and change its own systems.

## The pressure

For most tech employees, there is an implicit pressure to output more, which forces them to use more AI. Hype is one of the drivers. This has many bad side effects.

Burnout and increased workload are driven by constant context switching: pushing agents to fix their mess, delivering one more urgent feature, and reviewing one more large change.

Then there is what happens to how we think. Cognitive debt is worse than technical debt, because technical debt is visible in the code while cognitive debt is invisible until it bites. Because things move so fast, teams slowly start losing their understanding of how the system works.

That loss of understanding has a system level counterpart. Decoherence is caused by the unsustainable pace, and the system drifts over time.

At the individual level, de-skilling is a consequence of most features being prompted away.

The code quality also suffers a lot. AI tends to generate overly complex code that seems good at first glance and is not tested well enough.

These factors contribute to a lower reliability, more incidents, longer recovery times and an untrustworthy codebase.

If teams no longer understand the code, who is accountable when something breaks? Probably not the model. The person who pushed the PR may not have written it, may not fully understand it.  

Even companies heavily invested in AI are feeling this. [Amazon reportedly tightened code controls](https://www.businessinsider.com/amazon-tightens-code-controls-after-outages-including-one-ai-2026-3) after a series of outages, one of which was linked to its internal AI coding assistant, among other causes. The response was a 90-day "code safety reset" with additional reviews, approvals and documentation for critical systems. If a company with Amazon's resources has to add friction back into the process, the rest of us should pay attention.

## Measuring the wrong things

The number of pull requests goes through the roof, but this is no longer a good measurement (was it ever?).

My estimation is that the productivity improvements are much lower than the hype out there.

The short-term gains have a hidden long term cost. AI speeds up the first draft, but the rework and review costs arrive later.  

## The bottleneck moved

The bottleneck is no longer writing code; it is everything else around it, including dealing with the poor quality of it and long pull request reviews.

The answer is not to review less. Full output at every stage should be reviewed by humans, with the human kept in the loop. The problem is that the volume has outgrown the review capacity.

It has become really cheap to create prototypes, but the real work happens when code is productionised. You cannot run "one shot" code in an enterprise without expecting some serious issues.

Spec files cannot guarantee the correct features are implemented. Their size would be huge. You are better off writing the code.

Rather than take my word for it, these people, much smarter than me, with more experience and better choice of words, explain the situation clearly. Go and read their work.

https://www.ivanturkovic.com/2026/02/25/ai-made-writing-code-easier-engineering-harder/

> There is a phenomenon happening right now that most engineers feel but struggle to articulate. The expected output of a software engineer in 2026 is dramatically higher than it was in 2023. Not because anyone held a meeting and announced new targets. Not because your manager sat you down and explained the new rules. The baseline just moved.

> The numbers tell the rest of the story. Eighty-three percent of workers in the study said AI increased their workload. Burnout was reported by 62 percent of associates and 61 percent of entry-level workers. Among C-suite leaders? Just 38 percent. The people doing the actual work are carrying the intensity. The people setting the expectations are not feeling it the same way.

> This gap matters enormously. If leadership believes AI is making everything easier while engineers are drowning in a new kind of complexity, the result is a slow erosion of trust, morale, and eventually talent.

https://localghost.dev/blog/stop-generating-start-thinking

>Generated code is rather a lot like fast fashion: it looks all right at first glance but it doesn't hold up over time, and when you look closer it's full of holes. Just like fast fashion, it's often ripped off other people's designs. And it's a scourge on the environment.  

> Where I've seen LLMs do the most damage is where engineers outsource the thinking that should go into software development. LLMs can't reason about what the system architecture should be because they cannot reason. They do not think. So if we're not thinking and they're not thinking that means nobody is thinking. Nothing good can come from software nobody has thought about.  

> I'm not anti-progress, I'm anti-hype

https://haskellforall.com/2026/03/a-sufficiently-detailed-spec-is-code

>Misconception 1: specification documents are simpler than the corresponding code  
If you try to make a specification document precise enough to reliably generate a working implementation you must necessarily contort the document into code or something strongly resembling code (like highly structured and formal English).

> Specifications were never meant to be time-saving devices. If you are optimizing for delivery time then you are likely better off authoring the code directly rather than going through an intermediate specification document.  

> More generally, the principle of "garbage in, garbage out" applies here. There is no world where you input a document lacking clarity and detail and get a coding agent to reliably fill in that missing clarity and detail. Coding agents are not mind readers and even if they were there isn't much they can do if your own thoughts are confused.

https://cacm.acm.org/opinion/ai-didnt-make-programming-easier-it-just-made-it-differently-difficult/

> However, while AI-assisted programming tools can accelerate routine development tasks, they do not eliminate the need for human oversight, particularly when work requires conceptual reasoning rather than surface-level code manipulation. Every programmer knows AI can produce code that is syntactically correct yet semantically and subjectively flawed, meaning developers must still understand program structure well enough to detect errors, evaluate coding suggestions critically, and ask the necessary "why" and "why not" questions about causal behavior.

https://roderick.dev/writing/2026-11-28-finish-engineering/

> AI tools have made "it runs" cheap in every sense. That makes crossing over to "other people can rely on it" both harder to see and all the more critical.

> These observations suggest three things I see in practice:

> 1. Due to LLMs, polish stopped being a signal. "Looks done" is not done, and the screen no longer tells you how far along the work is.
> 2. Often, a builder may not understand what was built. Writing code used to leave its author knowing how it worked. Generation skips that step.
> 3. The handoff got expensive. Someone generates a rough version and passes it to a more capable team, who now have to spend time understanding something nobody really wrote.


https://leadership.garden/ai-speed/

> This year it published two years of telemetry from 22,000 developers, comparing low and high AI adoption. Task throughput per developer was up 33.7%. The median time a pull request spent in review was up 441.5%. Incidents per pull request more than tripled, and pull requests merged with no review at all were up 31.3%.

> Look at who is in each of those numbers. The author experiences the 33.7%. The reviewer experiences the 441.5%, and the on-call engineer gets the incidents. Ask the author, and you'll hear it's faster.

> What reaches the organisation after all that is small. DX tracked more than 400 companies from late 2024 to early 2026: AI usage rose 65% and median PR throughput rose 7.76%. Sam Newman, closing XT26 this year, put the real uplift in shipped code at 10 to 15 percent. That's a decent return for a tool. It is nowhere near what people tell me in the hallway.


https://graybeard.ing/the-religion-of-speed/

> People rush through the part where understanding is supposed to happen, then spend ten times longer cleaning up the consequences. The original rushed work gets recorded as "fast." The cleanup gets recorded as "unexpected." The rework gets recorded as "iteration." The confusion gets recorded as "alignment." The preventable failure gets recorded as "learning."

> This is how organizations end up with systems nobody trusts, processes nobody understands, meetings nobody wants, dashboards nobody believes, and workarounds that become load-bearing pieces of the business.

https://blog.sydorets.com/en/posts/almost-no-skill-required-to-cook-a-steak/

> AI can make you faster. It automates the repetitive stuff, spits out a starting point, explains code, helps you poke at ideas. What it can't do is replace your judgment. It can't define quality for you, can't decide which tradeoffs are acceptable, can't always catch the moment when something is technically correct but wrong in every way that matters.

> To build good software with AI, you still have to understand software.

> You need to know what you're actually asking for, how to judge what comes back, and when the machine is just confidently serving you charcoal.


https://tomwojcik.com/posts/2026-02-15/finding-the-right-amount-of-ai/

> The problem is that predictions come from people selling AI or trying to prop the stock with AI hype. They have every incentive to accelerate adoption and zero accountability when the timelines slip, which, historically, they always do. And "50% of code characters" at Google, a company that has built its own models, tooling, and infrastructure from scratch, says very little about what your team can achieve with off-the-shelf agents next Monday.

> But metrics don't capture what's happening underneath. The mental fatigue of reviewing code you didn't write all day. The boredom of babysitting an agent instead of solving problems. The slow, invisible erosion of the hard skills that made you good at this job in the first place. You stop holding the architecture in your head because the agent handles it. You stop thinking through edge cases because the tests pass. You stop wanting to dig deep because it's easier to prompt and approve. There's no spark in you anymore.


https://margaretstorey.com/blog/2026/02/09/cognitive-debt/

> But what can teams do concretely as AI and agents become more prevalent? First, they may need to recognize that velocity without understanding is not sustainable. Teams should establish cognitive debt mitigation strategies. For example, they may wish to require that at least one human on the team fully understands each AI-generated change before it ships, document not just what changed but why, and create regular checkpoints where the team rebuilds shared understanding through code reviews, retrospectives, or knowledge-sharing sessions.

> Cognitive debt tends not to announce itself through failing builds or subtle bugs after deployment, but rather shows up through a silent loss of shared theory. As generative and agentic AI accelerate development, protecting that shared theory of what the software does and how it can change may matter more for long-term software health than any single metric of speed or output.

https://www.rockoder.com/beyondthecode/cognitive-debt-when-velocity-exceeds-comprehension/

> The fundamental challenge is that organizations cannot optimize for what they cannot measure. Velocity is measurable. Comprehension is not, or at least not through any mechanism that currently feeds into performance evaluation, promotion decisions, or headcount planning.

> The gap will eventually manifest. Whether through maintenance costs that exceed projections, through incidents that require understanding no one possesses, or through new requirements that expose the brittleness of systems built without deep comprehension. The timing and form of manifestation remain uncertain. The underlying dynamic does not.

https://knlb.dev/essays/surrender

> This particular note is around exploring cognitive surrender: uncritically accepting whatever agents output without actually thinking, exploring or considering alternatives. Working this way is extremely fast, not particularly taxing, and unsurprisingly seductive.

> There's also a lot of peer pressure (or game theory) at work: if any of my colleagues have seemingly surrendered, then I'm only going to look worse if I spend too much time trying to do silly things like understanding what I'm working on. And, of course, while everyone else is a slop-cannon generating code faster than they can read it I can build a meticulously designed software factory manufacturing perfect designs. The sheer volume of work also appears remarkably productive – we've all talked about just how many more PRs we ship every day.


https://evanxmerz.com/post/ai-usage-generates-a-fragile-codebase/

> Here are the four most common ways that I have seen AI generating a fragile codebase.
1. AI writes shallow tests
2. AI writes overly complex ccode
3. Reliance on AI decreases human understanding
4. AI moves too quickly to maintain a high quality bar

> Four signs that you have a fragile codebase
1. AI generated codebases have more incidents
2. Recovery from incidents takes longer in AI codebases
3. AI generated codebases create errors that are only visible to users
4. AI results in a poor user experience


https://www.breck-mckye.com/blog/2026/11/software-is-breaking-down-at-a-systemic-level/

> This de-skilling of software engineers only shifts the balance of power even further away from developers - who can no longer raise the alarm. At its worst, AI turns tech workers into "meat proxies" who spend their days massaging prompts and letting Claude figure out if the work is actually complete.

> Claude generates code because the engineer wrote a prompt. The prompt comes from a ticket that was written with Claude. The project manager wrote the ticket based on a summary of a document, that was written by, and then summarised back, by Claude. The document uses statistics from a calculation, by Claude. The business is panicking about the stock market, and the stock market prioritises short term trends over long term engineering.


https://maevyn.codes/decoherence

> Decoherence grows relative to the rate of change of a system, and it increases faster the more decoherent a system is, resulting in runaway exponential growth. It is not a new phenomenon, and humans have always countered it through carefully finding ways to do more with less, unifying disparate patterns and models into a cohesive whole. However, the widespread use of AI is currently producing it at a rate that is unsustainable.


https://addyosmani.com/blog/comprehension-debt/

> The problem is that translating a spec to working code involves an enormous number of implicit decisions - edge cases, data structures, error handling, performance tradeoffs, interaction patterns - that no spec ever fully captures. Two engineers implementing the same spec will produce systems with many observable behavioral differences. Neither implementation is wrong. They're just different. And many of those differences will eventually matter to users in ways nobody anticipated.

> That window is closing. When AI-generated code is running in healthcare systems, financial infrastructure, and government services, "the AI wrote it and we didn't fully review it" will not hold up in a post-incident report when lives or significant assets are at stake.


https://mariozechner.at/posts/2026-03-25-thoughts-on-slowing-the-fuck-down/

> Then one day you turn around and want to add a new feature. But the architecture, which is largely booboos at this point, doesn't allow your army of agents to make the change in a functioning way. Or your users are screaming at you because something in the latest release broke and deleted some user data.

> You realize you can no longer trust the codebase. Worse, you realize that the gazillions of unit, snapshot, and e2e tests you had your clankers write are equally untrustworthy. The only thing that's still a reliable measure of "does this work" is manually testing the product.

https://www.slopmanifesto.com

> 7. A lot of slop comes from pressure. Companies are pushing their people to redefine what is humanly possible.

> 19. What shipped, who's using it, and how it's helping them matters FAR MORE than lines of code, prs merged, tokens spent, or the number of agents running in parallel.

https://spectrum.ieee.org/it-management-software-failures

> For those hoping AI software tools and coding copilots will quickly make large-scale IT software projects successful, forget about it. For the foreseeable future, there are hard limits on what AI can bring to the table in controlling and managing the myriad intersections and trade-offs among systems engineering, project, financial, and business management, and especially the organizational politics involved in any large-scale software project.

## Conclusion

I use AI at work and on personal projects. It is really useful, and sometimes it feels like magic. I keep trying to get better output from the models via various techniques.

The way it works is far from magic: at its core, it predicts the next token. Some big issues with LLMs are hallucinations and non-deterministic output.

I have been discussing the situation with friends and colleagues, and it looks like I am not the only one feeling it. I hope the hype fades once more of us realise AI is not magic.