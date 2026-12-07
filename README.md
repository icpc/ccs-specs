# Contest Control System specifications

This repository contains a set of related specifications for
interoperability between different contest control systems and tooling
that interacts with it. These specifications have been designed and
used in the contest of the ICPC World Finals, and have also been used
at various (sub)regionals; they are meant to be useful outside an ICPC
context as well.

The following specifications are present:

- Contest Control System requirements for the ICPC World Finals
- JSON Format: the shared data model defining the JSON objects used
  across these specifications.
- Contest API: an API specification for accessing information provided by a
  CCS.
- Contest Package Format: a format closely related to the Contest API for
  storing a contest on disk.

Furthermore, a tool and JSON schema specifications are available to
validate an implementation of the Contest API. Run `check-api.sh -h`
from the root of the repository for usage information.

There are multiple versions of the CCS specifications available on the
[documentation pages](https://ccs-specs.icpc.io/).

This is the draft of some future version of the CCS specification.

## Changes compared to the `2026-01` version

- Added a style guide to be used for all specifications.
- Split the former "CCS System Requirements" document into two documents:
  a generic [Contest Control System](ccs) specification defining what it
  means to be a CLICS-compatible CCS, and a
  [World Finals CCS Requirements](wf_requirements) document that defines
  the specific requirements for running the ICPC World Finals by
  referencing the former and mandating a specific subset of its optional
  capabilities.
- Extracted a new [JSON Format](json_format) specification containing
  the shared data model (JSON property types, object definitions, and
  notification object format) previously embedded in the [Contest API](contest_api). 
  The Contest API and Contest Package Format now reference this document for
  all shared object definitions.
- Renamed object sections in JSON Format from plural to singular (e.g.
  "Problems" to "Problem"), renamed "File" to "File reference" and
  "Notification object" to "Notification", and updated all cross-references
  accordingly.
- Added `score` field to [runs](json_format#run) for scoring contests,
  with a note that per-run scores are not well-defined for most problems.
- Restructured the `role` field on [persons](json_format#person) into a
  `roles` array of objects, each with a `type`, optional `title`, and
  optional `team_id`, to support persons with multiple roles.
- Added `coach` as a supported [account](json_format#account) type.
- Added `desktop` and `webcam` as known [file reference](json_format#file-reference)
  tags.
- Added `removed_intervals` to the [contest state](json_format#contest-state)
  object, allowing time intervals to be marked as disregarded for scoring
  purposes. Intervals must be non-overlapping and sorted by start time.
- Removed `contest_time` from [judgements](json_format#judgement) and
  [runs](json_format#run), as these values are not meaningful for scoring
  and would require unnecessary resending of objects when removed intervals
  change.
- Added `primary_rgb`, `primary_color`, `secondary_rgb`, and `secondary_color`
  fields to [teams](json_format#team) for t-shirt color information.
- Added [clarification category](json_format#clarification-category) object and `category_id`
  property to the [clarifications](json_format#clarification) object.
- Allow `max_score` in [problems](json_format#problem) to be `null` to represent an
  unbounded max score.
- Added `problems` to [scoreboard](json_format#scoreboard), giving the current
  `max_score` of each problem. Required for `score` contests.
- Made `compiler` and `runner` optional for
  [languages](json_format#language), matching the JSON schema.
- Removed the requirement from the [Contest Control System](ccs)
  specification that submission and clarification IDs are increasing.
- Added `score-time` as a `scoreboard_type` for
  [contests](json_format#contest) where ties in score are broken by time,
  and added a list of
  [known scoreboard types](json_format#known-scoreboard-types). The
  `score.time` property of the [scoreboard](json_format#scoreboard) is now
  only used in `pass-fail` and `score-time` contests.
- Added `ruleset` to [contests](json_format#contest), identifying how the
  scoreboard is computed and how teams are ranked, with a list of
  [known rulesets](json_format#known-rulesets).
- Moved the scoring rules from the [Contest Control System](ccs)
  specification to the definition of the `icpc`
  [ruleset](json_format#known-rulesets). The Contest Control System
  specification now refers to that ruleset.
- Added `time_resolution` to [contests](json_format#contest), specifying the
  resolution of the contest time of submissions for scoring purposes.
- The `penalty_time` of [contests](json_format#contest) is now required for
  the `icpc` ruleset, instead of for `pass-fail` contests.
- Added `scoreboard_type` to the [scoreboard](json_format#scoreboard), so
  that a scoreboard can be interpreted on its own.
- Added `subtask_scores` to [judgements](json_format#judgement), and the
  `best-subtask` and `best-subtask-latest`
  [rulesets](json_format#known-rulesets) that use them.

## References

- Website: <https://ccs-specs.icpc.io>
- Github: <https://github.com/icpc/ccs-specs>
- Problem package format specification: <https://icpc.io/problem-package-format/>
