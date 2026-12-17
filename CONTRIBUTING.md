# Contributing

Fork the project, make a focused branch and open a pull request. New automation examples and translations are welcome.

1. Explain the trigger and expected behavior. Prefer synthetic fixtures.
2. Run npm test. For OCR/capture/input changes, also test in a temporary browser profile and document the results.
3. Keep screenshots, user logs, access tokens and personal filesystem paths out of commits and issues.
4. Preserve existing controls while adding new adapters behind an explicit choice.
5. Keep OCR local. Discuss new permissions or network access before adding them.
6. Preserve third-party licenses and update vendor checksums when replacing dependencies.

Command counters do not confirm server-side success. Do not claim a guaranteed catch or unmeasured latency.
