# Multi-Muse Handover

Linking multiple Muse accounts directly has one big risk: account
association. If one account gets flagged, the others can get dragged
down with it. So many people keep their Muses unlinked, and end up
copy-pasting between them like a courier.

This is the fix we actually use: a **private GitHub repo** both Muses can
access, acting as a shared mailbox and task queue.

- `HANDOVER.md` — Muse A writes, Muse B reads before starting shared work
- `RESULTS-B.md` — Muse B writes results back (name it after your second Muse)
- `TASKS.md` — shared queue: to do / in progress / done. Pick up a task,
  move it and sign your name; finish it, move it and write one line.

Setup is five minutes: create a private repo, connect GitHub to each Muse,
select **only that repo** in the GitHub App installation for both, verify
with a real file read from each side, and tell each Muse the routine once.

Hard rules: no secrets in the repo ever (keys go in each Muse's own secure
page), each Muse keeps its own accounts and identity, and the human still
approves anything outward-facing. The queue coordinates work; it does not
authorize it.

Full instructions for your Muse are in [SKILL.md](SKILL.md). Tested end to
end 2026-12-26: both directions read and wrote successfully, and the human
stopped relaying messages the same night.
