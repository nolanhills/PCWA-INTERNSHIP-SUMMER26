# XML scenario authoring guide

Created by Nolan Hill for the PCWA Senior Scam Awareness Simulator.

## Scenario change checklist

1. Copy a comparable scenario, include the XML as project `Content`, and
   register the draft with `enabled="false"`.
2. Check that every scene is reachable and every choice has the intended
   destination and feedback, including shared destinations and loops.
3. Provide a transcript for every scene. Include new media as project
   `Content`, verify path and filename case, and exercise media fallback.
4. Enable the draft in an isolated test copy. Exercise every choice and
   ending, restart, menu, focus, and any run-scoped variables. Check the
   browser console and restore the draft flag before sharing the diff.

## Register the scenario

Save a `<playlist>` file under [prototypes/](prototypes/) and add it as
`Content` in the [Web Forms project](PrototypeWebApp.vbproj). Give the catalog
entry a unique ID, a positive stage estimate, and an application-relative URL.
Keep drafts at `enabled="false"`. The [catalog](prototypes/scenarios.xml) uses
this entry for Bank Fraud Scam.

```xml
<scenario id="bank-alert" approximateStages="5" enabled="true">
  <title>Bank Fraud Scam</title>
  <description>Practice responding to an unexpected bank text, a pressure call, a fake website, and a security-code request.</description>
  <file>prototypes/bank-alert-scenario.xml</file>
</scenario>
```

## Define routes and feedback

Put `<command>` elements in `<commands>`. The first command starts the run.
Match each command's unique `videoId` to a `<presentation><scenes><scene>`
with the same ID.

| Command | Destination or action |
| --- | --- |
| `prompt` | An `<option>` inside `<options>` uses its `id` as the destination scene ID. |
| `jump` | **Continue** follows `targetId`. |
| `download` | Displays simulated files. **Continue** follows `nextVideoId`. |
| `restart-or-quit` | Offers restart and return to the chooser. |
| `stop` | Displays the final outcome. |

These options from [Home Repair Scam](prototypes/home-repair-scenario.xml)
share one destination. Each has a unique `choiceId` for its feedback.

```xml
<option id="written-estimate" text="Invite them inside to discuss the repair" choiceId="invite-inside"></option>
<option id="written-estimate" text="Speak through the door and ask for their business information" choiceId="speak-through-door"></option>
```

Match each option to a presentation choice by `choiceId`. Keep
`destinationVideoId` aligned with the option's `id`. Older choices without
IDs can match by destination when it is unambiguous.

## Write the presentation

List the named milestones in `<stages>`. Set each scene's `stageIndex` to its
one-based position and `stageName` to its label. Give every scene an artifact
and transcript. Add a question and feedback to prompts, and an `<outcome>`
with a label, heading, and explanation to stop scenes. Use `safe`, `risky`, or
`dangerous` for classifications. Add shared takeaways in `<finalReview>`.

This shortened excerpt shows how the first Home Repair option gets its feedback.

```xml
<choices>
  <choice choiceId="invite-inside" destinationVideoId="written-estimate" classification="dangerous">
    <title>Invite them inside to discuss the repair</title>
    <feedback heading="An unexpected contractor should not be given immediate access">
      <explanation>Independently verify the contractor before discussing the work.</explanation>
    </feedback>
  </choice>
</choices>
```

For run-scoped amounts, Home Repair declares the following inside
`<variables>`. Use `{{depositAmount}}` in learner-facing text. The value
stays stable during the run and is redrawn on restart.

```xml
<money id="depositAmount" values="1500,2000,2500,3000" currency="USD" />
```

## Add media and transcripts

Put `<media>` and `<transcript>` inside `<artifact>`. This reference is
from [Bank Fraud Scam](prototypes/bank-alert-scenario.xml).

```xml
<media video="media/bank-alert/BankFraudVideo1.mp4" available="true" />
```

Use case-correct relative URLs. Set `available="false"` for planned media
or omit the element when no media is needed. Video supports `poster` and
WebVTT `captions`. For an audio-only player, use an `audio` attribute in an
artifact of type `audio`. Write transcripts that include the evidence a
learner needs even when a clip cannot play.
