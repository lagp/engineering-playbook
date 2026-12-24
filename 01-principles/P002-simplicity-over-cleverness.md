# P002 · Simplicity over Cleverness

> Prefer the solution the next developer understands at first reading, even when a smarter one exists.

## Why

Code is read far more often than it is written. Every clever trick, every copy that drifted slightly from the original and every abstraction nobody asked for makes the next change slower and riskier.

Simple does not mean short or naive. It means there is one obvious place to look, one obvious way to change it, and no surprises when you do.

## In practice

- **One concept, one place.** When the same logic exists in several copies, I unify it, but only once the copies are really the same thing and not just similar code.
- **Explicit over magic.** Configuration and naming that can be read beat conventions that must be memorised.
- **Remove before adding.** Dead code, obsolete reports and unused paths are deleted, not commented out. The history keeps them.
- **Make failures visible.** A tool that hides its output, or fails for reasons unrelated to the code, is replaced by one that says clearly what went wrong.
- **Measure the result by the next change,** not by lines of code.

## Example: eight copies of the same thing

A port logistics application managed eight kinds of business partners: carriers, customers, shipping agents, shippers, shipowners, stevedores, suppliers and consignees. Each one had its own controller, its own DTOs and its own request objects, and almost all of them were identical. A fix in one had to be repeated in the other seven, and sometimes it was not.

I unified them into a single generic controller configured by profiles, one per kind of partner, and did the same with the agent form in the web application.

The change touched 269 files, and the total size barely changed: about 5,400 lines added and 5,600 removed. The gain was not fewer lines. It was that a change to how partners behave now happens in one place, and the differences between them are written down as configuration instead of hidden in eight copies.

## Trade-offs

- **A generic solution can become the clever one.** Unifying only makes sense while the variants share the same behaviour. When one starts needing many exceptions, it deserves its own code again.
- **Duplication is sometimes cheaper.** Two copies that will evolve separately are easier to live with than the wrong abstraction.
- **Large refactors carry risk.** They need tests around the behaviour first, and a review that someone can actually follow.

## Related

- [P001 · Understand Before Coding](P001-understand-before-coding.md)
- [P003 · Design for Change](P003-design-for-change.md)
- P004 · Maintainability First (coming)

## Revision history

| Version | Date | Summary |
| --- | --- | --- |
| 1.0 | 2026-12-24 | First version |
