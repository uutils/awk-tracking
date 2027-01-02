# Various tracking tools for awk

[![CI](https://github.com/uutils/awk-tracking/actions/workflows/gnu-data.yml/badge.svg)](https://github.com/uutils/awk-tracking/actions/workflows/gnu-data.yml)

Tracking the evolution of https://github.com/uutils/awk

## GNU testsuite comparison

Below is the evolution of how many GNU tests uutils/awk passes.

![GNU testsuite evolution](gnu-results.svg)

Refreshed twice a day by github actions. Changes are documented in the json file ([gnu-result.json](gnu-result.json)).

## onetrue-awk testsuite comparison

Below is the evolution of how many [onetrue-awk](https://github.com/onetrueawk/awk) tests uutils/awk passes.

![onetrue-awk testsuite evolution](onetrue-results.svg)

Changes are documented in the json file ([onetrue-result.json](onetrue-result.json)). The tests where gawk and onetrue-awk differ are skipped.

Remaining GNU failures are tracked in https://github.com/uutils/awk/issues/251.

The workflow and the graph are shared with the other uutils tracking repositories, see [uutils-tracking](https://github.com/uutils/uutils-tracking).

Compares only the Linux execution.

Based on:
* https://github.com/uutils/awk/blob/main/util/run-gnu-testsuite.sh
* https://github.com/uutils/awk/blob/main/util/run-onetrue-testsuite.py
