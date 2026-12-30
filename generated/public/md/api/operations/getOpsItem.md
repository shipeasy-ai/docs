# Get one queue item

Source: https://docs.shipeasy.ai/api/operations/getOpsItem

> >-

Fetch a single queue item by its per-project `number` or full id. An
agent's read also carries `brain`: the decisions, pitfalls and conventions
the project brain ties to the item. Read them before you design.

`brain` holds up to five notes, best first, each with why it is there; a
decision carries what was chosen, over what and why. Follow them, or say
why not. Open one with `ops brain get <slug>`, and ask for more (by task
words or by the files you will touch) with `ops brain brief`.

An item linked to others (blocked by / blocking / duplicate of) carries its `group`: every connected item, and the `master` agent runs work through. Pass `include=linked` to inline the other members' content as `linkedItems`, so one call reads the whole group.

Read it before you investigate. A bug that only some users hit is often caused by one of those. It is a snapshot from filing time, so check the entity's current state too.

A public report filed for one user or account carries `scope`. While `scope.flag` is `null`, nobody has decided whether the change is for them alone: if it reads as specific to them, ask with the `limit_to_scope` action before you build. Once `scope.flag` is set, build the whole change behind that flag's `key`.

**Use cases**

- **Inspect one item** before updating its status or linking a PR.
- **Pick up linked work** — `include=linked` reads the master and everything tied to it before a run starts.
- **Debug a public report** against the reporter's own feature state in `context.reporter`.
