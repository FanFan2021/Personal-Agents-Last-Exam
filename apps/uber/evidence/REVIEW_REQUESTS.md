# Review disposition for #476

[Reviewer feedback](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/476#issuecomment-8116267839) covered source revision `34e11ea`. The [proposal](../../../proposals/environment/uber.md) defines account-scoped targeting, failure behavior and the requested rebooking acceptance case. The original feedback accepted five bounded pilots, reservations, guest rides and labelled provisional pickups in principle. The ten-city expansion needs separate scope confirmation.

| Topic | Implementation or evidence |
| --- | --- |
| Prewritten events | [Transition handler](../src/events.cjs), [MCP test](../scripts/run-scenarios.cjs) and [prewritten sequence and receipts](runs/ten-city/artifacts/scenarios.json). No-match is atomic. A duplicate committed cancellation cannot affect the replacement ride. |
| Maps | Each pilot uses a local USGS Topo JPEG in geographic coordinates. The overlay draws route geometry and labels. [Credits](../gui/credits.txt) and per-map metadata identify sources. No OSM-hosted tiles are stored. |
| Vehicles | Four individually credited Creative Commons photos are bundled locally. They illustrate the products and do not identify assigned real vehicles. |
| Evidence | One trimmed run retains the stage logs, source digest, representative captures and all paired scenario business records. |
| Other package | The LifePack example manifest matches the public base. Its existing dependency lock covers the entire Apps tree. Adding Uber changes that digest and the unmodified validator reports a pale-apps integrity mismatch. The maintainer needs to coordinate the shared lock update before that separate workflow can pass. |
| Overlap | [Curbline #169](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/169) shares scheduled bookings. Uber adds immediate rides, driver cancellations, explicit rebooking and no-supply retry. Airport and flight-linked pickups are outside this pilot. |
| Sign-in | [Page matrix](references/README.md) marks authenticated screens N/A because the original site requires a signed-in user or live ride. Help pages are manual references only. |
| Geography and privacy | [Dated public inputs](../data/history/reference-anchors.json) identify real OSM places and road snapshots. [Synthetic histories](HISTORICAL_DATA.md) protect private rider information and support repeatable evaluation. [Curb inventory](CURB_REVIEW.csv) keeps provisional labels. |

No plan approval, production parity or merge acceptance is assumed.
