# Application architecture

IIS serves [AccessiblePrototype.aspx](../PrototypeWebApp/AccessiblePrototype.aspx)
and uses it as the default document. The browser holds the scenario run.
VB.NET page and application hooks contain no scenario logic.

```mermaid
flowchart LR
    Page["Web Forms page and CSS"] --> Renderer["JavaScript renderer"]
    Renderer <--> Engine["Scenario engine"]
    Engine --> XML["Catalog and scenario XML"]
    Renderer --> Media["Native media players"]
```

| Source | Responsibility |
| --- | --- |
| [scenario-engine.js](../PrototypeWebApp/Scripts/scenario-engine.js) | Loads XML and resolves commands and destinations. |
| [accessibility-simulator.js](../PrototypeWebApp/Scripts/accessibility-simulator.js) | Renders views, handles choices and focus, and records the learner's path. |
| [accessibility-prototype.css](../PrototypeWebApp/Content/accessibility-prototype.css) | Styles text sizes, focus, feedback, and responsive layout. |

1. The renderer loads the catalog and displays enabled entries in catalog order.
2. Selecting a scenario loads its XML. The introduction precedes the first
   command. Scene presentation supplies the content, with catalog or generic
   defaults where applicable.
3. A choice opens feedback. **Continue** follows the destination in XML.
   Choices shuffle once per scene per run while keeping their XML destinations.
4. A `stop` displays the authored outcome and the learner's decision history.
   There is no numeric scoring.

Restart clears the run and redraws any declared money values. Reloading the
page loses progress. Text size persists through `localStorage` when available.

Unavailable supplemental video is omitted, and failed supplemental video is
removed. Unavailable primary media shows a notice. Transcripts and choices
remain usable. If first-scene autoplay is blocked, the native Play control is
available. See the [accessibility reference](../PrototypeWebApp/ACCESSIBLE-PROTOTYPE.md).
