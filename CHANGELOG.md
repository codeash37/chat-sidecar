# Changelog

## Unreleased

- **Background**: grouped like Subagents, under foldable `Servers` and `Tests` headings (Tests filled blue while a run is on). Groups with nothing up start folded into one line that names them; a surefire run sits under the `mvn test` that started it; test counts read `30/40 tests` or `30 tests done` instead of a bare number.

## 0.7.0

- **Tasks for me**: a session takes on the tasks of a session that went quiet after it joined (a quick resume), on its next heartbeat instead of never; `list_tasks` says how many tasks wait in another session of the project instead of only "No tasks match".
- **Tasks for me**: a session that draws nowhere (the SDK, an IDE agent such as IntelliJ's) no longer takes on other sessions' tasks, which the user could not see there.
- **Tasks for me**: in a session where nothing draws the sidecar (an Orca chat tab, a `-p` run), `assign_task` is refused and Claude is told to ask with `AskUserQuestion` instead, so no task is left where the user can't see it.

## 0.6.0

- **Subagents**: agents started by another agent (an orchestrator's feature agents, reviewers, testers) sit under its card as rows; finished ones fold to a count, and a row opens the child's full card.
- An agent that ends a turn while it waits on agents it started stays in Running instead of flipping to Finished.

## 0.5.0

- The pane, its sections, the plan band and connector detection are rewritten from a behavior spec (`SPEC.md`); features, settings, commands and tools are unchanged.
- Connector logos come from Simple Icons (CC0); a service without one shows a letter badge.

## 0.4.0

- Tasks are answered in the **Tasks for me** section; the separate My tasks pane is gone.
- **Answered** lists the session's closed tasks; **Elsewhere** shows its count when folded.
- The plan band shows `● N for you` while tasks wait.
- **Bar style** setting: gradient, segments, line, dots, pixel.
- **Git** section: base branch, worktree, main repo.
- **Background** lists every watched port, warns when another process holds one, and shows details on press.
- The pane shows its title. Subagent groups: only Running is filled.

## 0.3.0

- Settings screen: sections on/off and order, Background ports, plan band colour.
- Task system (from human-in-the-loop) built in; Elsewhere preview.
- Renamed from chat-pane to chat-sidecar.

## 0.2.0

- Background section: servers on watched ports and test runs with progress.

## 0.1.0

- First version: To-do, Subagents, Connectors, Context files, Skills, plan band.
