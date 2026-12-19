# ElastAlert2 Rule Validator: demo

[![Validate ElastAlert2 rules](https://github.com/kingchun1991/elastalert2-rule-validator-demo/actions/workflows/validate-rules.yml/badge.svg)](https://github.com/kingchun1991/elastalert2-rule-validator-demo/actions/workflows/validate-rules.yml)

This repository is an example of ElastAlert2 rules checked in GitHub Actions
with [elastalert2-rule-validator-action](https://github.com/kingchun1991/elastalert2-rule-validator-action).
The check is offline. It runs in the ElastAlert2 image with networking off, so
no Elasticsearch or OpenSearch is needed and no alert is sent. It needs a Linux
runner with Docker, such as `ubuntu-latest`.

Copy this layout and [`.github/workflows/validate-rules.yml`](.github/workflows/validate-rules.yml)
into your rules repository to get started.

## Layout

```
rules/                         one file per rule
validate/<rule>/sample/*.json  sample logs (OpenSearch/Elasticsearch exports)
validate/<rule>/expect/*.json  expected result for the sample with the same name
custom-modules/                optional: custom alerters used by some rules
broken-examples/               rules that fail on purpose, to show the errors
```

## The rules

| Rule | Type | Test level | Samples |
| --- | --- | --- | --- |
| `api_error_burst` | frequency per service | Count | a raw OpenSearch `_search` response (1 alert); 4xx only (0, removed by the filter); errors spread over services (0, `query_key`) |
| `login_brute_force` | frequency per user | Count | an attack on one account (1); typos by many users (0) |
| `payment_declined` | any, `realert` 1 min | Count | 2 matches, 1 alert after re-alert; another service (0, removed by the filter) |
| `disk_space_low` | any, custom file-log alerter | Log pattern + Count | the exact alert line written by the alerter |
| `nightly_backup_missing` | flatline | Static | none: schema, load and syntax checks only |

The samples marked 0 are **negative samples**: logs the rule must ignore. They
catch filters that match too much.

## Workflows

| Workflow | What it shows |
| --- | --- |
| [`validate-rules.yml`](.github/workflows/validate-rules.yml) | the action as a step, on push, pull request and `v*` tags, with a commented deploy job that runs only if validation passed |
| [`validate-rules-reusable.yml`](.github/workflows/validate-rules-reusable.yml) | the same check as a one-line reusable workflow |
| [`show-errors.yml`](.github/workflows/show-errors.yml) | run it manually: the action on `broken-examples/`, to see ERROR rows, annotations and the report |

## Broken examples

| Rule | Reported |
| --- | --- |
| `checkout_errors` | `EXPECT_MISMATCH`: a typo in a filter field, so the outage sample gives 0 alerts instead of 1 |
| `wildcard_search` | `FILTER_EXPENSIVE_QUERY`: a leading wildcard |
| `polls_too_often` | `RULE_INDEX_TOO_BROAD`, `RULE_NO_FILTER`, `RULE_RUN_TOO_OFTEN`, `RULE_QUERY_WINDOW_TOO_LARGE` |
| `bad_schema` | `SCHEMA_INVALID`: no `index` |
| `hardcoded password: smtp` | `RULE_PLAINTEXT_SECRET` (the value is never printed), plus the WARN `RULE_NAME_SPECIAL_CHAR` |

## Add a test for your rule

1. Export real logs from OpenSearch Dashboards or Kibana: **Discover → Inspect →
   Response**, or a `_search` in Dev Tools. Save the export as
   `validate/<rule>/sample/<case>.json`. Remove personal data first.
2. Write `validate/<rule>/expect/<case>.json`, e.g. `{"alerts": 1}`.
3. Add a negative case with logs that must **not** alert: `{"alerts": 0}`.

## Run it locally

You need Docker:

```bash
git clone https://github.com/kingchun1991/elastalert2-rule-validator-action ../elastalert2-rule-validator-action
CUSTOM_MODULES_DIR=custom-modules ../elastalert2-rule-validator-action/run.sh --rules-dir rules --validate-dir validate --report-dir report
```

Then open `report/validation-report.html`.

## License

Apache-2.0.
