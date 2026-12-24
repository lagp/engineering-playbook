# P001 · Understand Before Coding

> Before changing a system, understand the problem it solves, how it works today and what the change will cost later.

## Why

Most of my career has been spent joining applications that were already in production. In that situation the expensive mistakes are rarely typos. They are changes that solve the wrong problem, break an assumption nobody wrote down, or make the next change harder.

Code written quickly on top of a system you do not understand is a debt that someone pays later, often you. Understanding first is not slowness: it is what keeps the work that follows small.

## In practice

Before I write code, I want clear answers to four questions:

1. **What problem are we solving, and for whom?** A ticket describes a request; I look for the need behind it.
2. **How does the system work today?** Its structure, data flow, dependencies and the conventions the team already follows.
3. **What depends on what I am about to change?** Other modules, other teams, other services, the deployment.
4. **How will we know it works?** An acceptance criterion, a test, or at least a way to check it by hand.

Day to day, that means:

- I run the application and read the existing code before proposing a redesign.
- I talk to the people who use or maintain it. A short conversation often saves days.
- I write down what I learn, in the pull request, the README or a decision record, so the next person does not have to rediscover it.
- When the answers are not available, I make the uncertainty explicit and choose the change that is easiest to reverse.

## Example: a delayed frontend at ULMA Packaging

I joined the project when it was already behind schedule. Estimated at three weeks, it ended up running for more than a year. My scope was the Angular frontend.

Instead of adding features on top of the existing code, I first looked at why progress was slow. Two things stood out: the project structure made each change harder than the last, and the frontend could not move forward while it waited for the backend.

That understanding shaped the work:

- I reorganised the project structure before building on it.
- I introduced a fake server, so the frontend could progress independently of the backend.
- With a backend colleague, I set up CI/CD with GitLab and Docker, the first use of Docker in the company, so every change reached the development environment automatically.

Multilingual support and the Keycloak integration then landed on a base that could carry them, and the client congratulated the company on the result.

## Trade-offs

- **Understanding has a cost too.** During an incident, restore the service first and understand afterwards.
- **Not everything can be known up front.** A small prototype is a valid way to learn, as long as it is treated as a learning tool and not as the final code.
- **It is not an excuse for endless analysis.** The goal is enough understanding to make the next decision well, not complete knowledge of the system.

## Related

- [P002 · Simplicity over Cleverness](P002-simplicity-over-cleverness.md)
- [P003 · Design for Change](P003-design-for-change.md)

## Revision history

| Version | Date | Summary |
| --- | --- | --- |
| 1.0 | 2026-12-24 | First version |
