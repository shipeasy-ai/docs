# Read the brief before you change something

Source: https://docs.shipeasy.ai/api/operations/getBrainBrief

> >-

Call this BEFORE you design or change anything in an area: what did the
team already decide, what breaks here. Returns the few decisions, pitfalls
and conventions tied to an item (`item`), the files you will touch
(`paths`) or the task in words (`task`), and why each is there.

Pass at least one of `item`, `task` and `paths`; together they narrow the
brief. Notes come best first: linked to the work through the graph (the
item's neighbourhood, whatever links to those files), then sharing a
project tag with the item, then matching the words. A decision carries
what was chosen, over what and why. Follow what the brief says, or say
why not; open a note with `ops brain get <slug>` when its line is not
enough. Only active knowledge is returned, and never the answers to the
item's own questions (the item already carries those). `ops get` and
`ops ack` carry the same brief for their item as `brain`.

**Use cases**

- **Picking up an item** — `ops brain brief --item 42`.
- **Before editing code** — `ops brain brief --paths apps/web/src/checkout/retry.ts,apps/web/src/billing`.
- **Before designing** — `ops brain brief --task "retry failed card captures"`.
