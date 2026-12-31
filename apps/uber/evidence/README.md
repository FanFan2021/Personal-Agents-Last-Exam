# Uber 0.8.0 review evidence

The [ten-city design](../../../proposals/environment/uber.md) and [response to review](REVIEW_REQUESTS.md) describe the requested account selector, city expansion and remaining decisions. This is local verification. The scope change awaits review.

| Test | Result |
| --- | --- |
| [Clean-room stages](runs/ten-city/clean-room-report.json) | 41 passed, including candidate and public-base validation |
| [Prewritten event acceptance](runs/ten-city/artifacts/scenarios.json) | Driver cancels A, no-match rollback, explicit B booking, duplicate cancellation replay, one paid settlement and identical reset |
| [Ten cities × four outcomes](MATRIX.md) | 40 pairs and 80 executions with identical reset replay |
| [Reservations and guest rides](runs/ten-city/artifacts/booking/report.json) | 150 checks |
| [Requirements and driver cancellation](runs/ten-city/artifacts/requirements/report.json) | 70 checks |
| [Rider pages](runs/ten-city/artifacts/web-pages/report.json) | 28 checks, Chromium 141.0.7390.37 |
| [Public geography and private histories](HISTORICAL_DATA.md) | 614 provisional places, 37,244 directed routes and 3,360 synthetic trips |

[Workflow captures](WORKFLOWS.md) include the [Boston quote](runs/ten-city/artifacts/cities/boston-quote.png). See the [comparison gallery](references/comparison.html), [layout eligibility](references/README.md), [image credits](../gui/credits.txt), [scope limits](SCOPE.md) and [reproduction instructions](CLEAN_ROOM.md).

Tested source `28fc058051ce851c6fef356f36503ced957dc116` against public baseline `40393ae0b3678ed39435542f184b6b4c48c08ea4`. [Source manifest](runs/ten-city/source-manifest.json) covers 998 files, payload SHA-256 `8c41ba6f86302ec2256455226cc5179e939442b4c55cc4978e6be1f4404bd7c9`. The [retained evidence manifest](runs/ten-city/artifact-manifest.json) covers 170 files. Only one run is published. It includes representative screenshots, full test outcomes and all paired scenario records. Repeated captures and redundant seed snapshots are omitted.

The separate LifePack example manifest was restored to the public baseline as requested. Its dependency hash covers the entire Apps tree, and its integrity check fails with Uber added. The Uber clean-room results do not include the LifePack suite.
