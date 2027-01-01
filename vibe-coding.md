# Vibe Coding Is Good, Actually

Executives were the first vibe coders.

I can't remember where I first heard that idea, but it stuck with me. Somebody describes a problem, explains what they'd like to have, and asks somebody else to build it. They may have no idea how the code works. What they do have, hopefully, is a good understanding of what they need.

Of course, a developer is going to come back with questions. What should happen in this situation? Who is allowed to do that? What if two people do it at the same time? The person who wanted the software now has to figure out what they actually meant.

I think that's one of the most interesting parts of vibe coding.

I'm a security guy, not a software developer by trade. Working with coding agents has made me far more interested in how software is put together. I'm learning things I probably wouldn't have gone out of my way to learn otherwise, because now there's something I want to make. I can see it work, change it, break it, and try to figure out why it broke.

I also think there's value in doing this even if you never end up using the thing you built.

## Figuring out what you actually need

I've been working on a little tool to keep track of recurring work. The details of the work would still live elsewhere. This would be more of a cadence keeper, somewhere I could look at the next week, the next couple of weeks, or the next month and see what needs to get moving.

That seems simple enough until you start trying to build it.

Take a quarterly task due January 15. If somebody completes it on January 10, when should it be due again? April 10 or April 15?

I want April 15. But suppose the task involves replacing something that is only good for three months after it's replaced. In that case, April 10 might be exactly the right answer. So now there's a distinction between maintaining a fixed schedule and setting a new due date based on completion. I hadn't needed to articulate that distinction until I tried to make the tool.

I'm also wondering whether I could accomplish most of what I want with a few lists and a calendar. Maybe that's the answer. I don't particularly care if I end up using the software I built as long as I have a better way of doing the work.

There's something useful about that whole exercise. You're taking a vague idea and working through the situations that would have to be accounted for in real life. Somebody who manages a process might come away from it with a much better understanding of that process, regardless of what happens to the code.

I'd love to see more people doing that.

## When somebody else depends on it

Coming from security, I have a pretty understandable interest in what happens between the first time an app works and the point where somebody puts real information into it.

Can I save something and get it back? Can somebody else see it when they shouldn't? What happens when two people make conflicting changes? Can I recover the data if the system fails? The fact that I had a good experience clicking through the app doesn't answer those questions.

I'd want somebody who understands the implementation to look at it. I'd want to test the things that would be particularly painful to get wrong, including a restore, and fix what we found before asking other people to depend on it.

This is where the executive analogy is useful again. If you ask somebody to build software and they tell you it isn't ready, the decision to ship it anyway is yours. Delegating the work doesn't absolve you of responsibility for the outcome. Using an agent doesn't change that.

I don't think the answer is to discourage people from building. I think we should make it easier for them to build on top of things that are already well understood. Why should an agent be inventing a new approach to authorization or input validation for every little application? I'd rather give it components with clearly defined behavior, restrictions, and tests, then have it do the work that's actually unique to the application.

There's plenty of room for developers in that picture. Somebody still has to build, review, maintain, and improve those foundations. And somebody has to understand where they apply and what the application must handle on its own.

I like that people who might never have thought about software design are now working through these kinds of problems. I'd encourage them to keep doing it, even if half the projects never see the light of day.

Just pay attention to the moment your experiment becomes something somebody else is counting on. The bar goes up considerably at that point, and you don't get to delegate the decision about whether you've cleared it.
