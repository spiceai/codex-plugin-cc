# Changelog

## 1.2.0

- Require separate, evidence-backed assessments of sabotage and artificial limits on every adversarial review.
- Show both checks in the report and JSON. Refuse approval for unresolved checks or material findings.

## 1.1.0

- Return the engine and job ID in review JSON. Pin branch adversarial reviews to the reported head, base and merge-base commits.
- Keep session data separate across review plugins and remove only the ending session's jobs and logs.
- Serialize job index updates, write records atomically and retain running jobs during pruning.
- Mark incomplete or malformed adversarial responses as failed reviews.
- Install the Spice AI fork with `/plugin marketplace add spiceai/codex-plugin-cc` and `/plugin install codex@spiceai-codex`.

## 1.0.0

- Initial version of the Codex plugin for Claude Code
