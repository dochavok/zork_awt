# Enchanted Realms: One Ring — Design Reference

## Source of Truth for Game Design

All game design decisions are recorded in `c:\zork_awt\AWT_story_line\`:

| File | Contents |
|------|----------|
| `locations.md` | Every room: description, connections, items present, mechanics triggered, NPC states |
| `npcs.md` | Every NPC: dialogue states, quest role, name-use triggers |
| `items.md` | Every item: room/inventory descriptions, location found, quest use, consumable/missable flags |
| `quests.md` | All 50 quests: discovery trigger, steps, rewards, May's hint tiers, prerequisites, cascade effects |
| `traps.md` | All traps: mechanics, location, disarm methods, consequences |
| `mechanics.md` | All confirmed game mechanics and systems (combat, corruption, dice, parser verbs, etc.) |
| `ring-rituals.md` | One Ring critical path end-to-end: three artifact quest lines, Church of All rituals |
| `gameplay design.md` | Core systems reference: classes, economy, combat framework, NPC deep dives, world overview |
| `operations.md` | Not design: how to build, check and release `Roundabout.exe` (build script, versioning, GitHub release) |

## The Rule

**When designing anything new, update the relevant file above immediately.**

Do not store design decisions in memory files. Memory is for session context and cross-session reminders only — not authoritative content. If a design decision lives only in memory, it will eventually be lost.

## Working Rules

- **Show new game text before writing it.** Room descriptions, dialogue and item text go to Craig for review first. Write them to a source file only once he approves, however simple they look.
- **Keep lines in the design files under 400 characters.** Grep cuts off longer lines (`[Omitted long matching line]`), which hides dialogue from searches. Break dialogue and descriptions at sentence or clause boundaries, one beat per line.
- **Diagnose before fixing.** When a test passes or fails unexpectedly, first find out what's wrong and why (code, git history, test output, the design docs) and report that. Only then propose a fix. Never change a passing walkthrough to match an engine change without asking: a test that compares walkthrough to engine can't catch both being wrong against the design.
- **Phase 1 (`zork_python/`): the ZIL source beats the walkthroughs.** Check behaviour in `1dungeon.zil`, `1actions.zil` and `gverbs.zil` before following a walkthrough. Where the Python port and the ZIL disagree, the port is wrong. `Research Report.md` summarises Zork I's mechanics (scoring, treasures, lamp life, puzzles); read it before the ZIL.
- **Chance checks must work under `_always_max`.** The walkthroughs patch `random.randint` to always return its upper bound (`roundabout/walkthrough_runner.py`). With `chance` as the event's probability, write the check as "happens if `randint(1, 100) <= chance`" or "skipped if `randint(1, 100) > chance`". Never write "skipped if `randint(1, 100) <= skip_chance`": under the patch that guard never fires, and the event happens every time (the thief once robbed the player on every turn because of this).

## Reading Order for a New Session

To get full context on the current state of the game, read in this order:
1. `gameplay design.md` — systems, classes, economy, DM NPCs
2. `locations.md` — world geography and dungeon layout
3. `quests.md` — quest status and cascade
4. `ring-rituals.md` — critical path status
5. `npcs.md` and `items.md` as needed for specific design work
