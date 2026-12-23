# Project status

Reviewed December 23, 2026. The stable entry point is
[AccessiblePrototype.aspx](../PrototypeWebApp/AccessiblePrototype.aspx) on
[`main` at `44d6f2a8ea8be24bee895b0258c8141ae2b1a866`](https://github.com/nolanhills/PCWA-INTERNSHIP-SUMMER26/commit/44d6f2a8ea8be24bee895b0258c8141ae2b1a866).

- **Main** has [10 enabled scenarios](../README.md#enabled-scenarios) and
  95 MP4s referenced by scene XML and the Web Forms project. Another 97
  scenes mark media unavailable and have transcripts. No caption or poster
  files are tracked.
- **Book 2** is [one unmerged commit ahead at `7eee67ee3872e9a1b018b95b29d727e85139c5ed`](https://github.com/nolanhills/PCWA-INTERNSHIP-SUMMER26/commit/7eee67ee3872e9a1b018b95b29d727e85139c5ed).
  It adds ten disabled banking scenarios with project entries and no new
  media. Before enabling them, review the content and run the
  [authoring checks](../PrototypeWebApp/SCENARIO-XML-GUIDE.md#scenario-change-checklist)
  in Web Forms and the static package.
- **Verified** in the December review were XML and media references,
  JavaScript syntax, NuGet restore, Debug and Release rebuilds, and static
  package generation and ZIP contents.
- **Still to verify** are browser routes, keyboard and screen-reader behavior,
  reflow, media playback and failure states, and hosting. Progress is
  approximate and resets on reload.

Track tasks and priorities in Microsoft Planner. Two audit findings to carry
there are the [Medicare](../PrototypeWebApp/prototypes/medicare-scenario.xml)
`copay` / `ask-copay` mismatch and the difference in accepted catalog flags
between the engine and static builder. Use explicit `true` and `false` in the
catalog.
