# Twinstack Action

Run your AI agent against stateful copies of Gmail, Slack, Stripe, GitHub, HubSpot, Notion and more on every pull request. Nothing reaches real people, inboxes or money.

Each pull request gets one comment: what passed, what failed and why, and how that compares with the base branch.

## Set up

1. Create an API key in the [Twinstack dashboard](https://twinstack.dev/dashboard/settings) and save it as a repository secret named `TWINSTACK_API_KEY`.

2. Add `twinstack.yml` to your repository:

   ```yaml
   agent: node agent.js              # runs once per trial
   scenarios:
     - support/refund-duplicate-charge
     - tag:prompt-injection          # every scenario with this tag
     - ./evals/late-delivery.yml     # your own, next to your code
   trials: 3
   min_pass_rate: 0.66
   ```

   Your agent reads its task from `TWINSTACK_TASK`, and gets the sandbox's keys and base URLs (`GMAIL_ACCESS_TOKEN`, `SLACK_API_URL`, …) as environment variables. It never sees your Twinstack key.

3. Add `.github/workflows/agent.yml`:

   ```yaml
   name: Agent tests
   on:
     pull_request:
     push: { branches: [main] }      # gives pull requests something to compare with
   permissions:
     contents: read
     pull-requests: write            # for the comment
   jobs:
     twinstack:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v7
         - run: npm ci
         - uses: abhinavcdev/twinstack-action@v1
           with:
             api-key: ${{ secrets.TWINSTACK_API_KEY }}
           env:
             OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}   # whatever your agent needs
   ```

## Inputs

| Input | Default | |
|---|---|---|
| `api-key` | required | Your Twinstack API key |
| `config` | `twinstack.yml` | Path to the config file |
| `agent`, `scenarios`, `trials`, `min-pass-rate`, `fail-on`, `needs-review` | from the config file | Override the config file. `scenarios` takes one per line |
| `comment` | `true` | Comment the results on the pull request |
| `github-token` | the job's token | Token used for the comment |

`fail-on: regression` lets scenarios that already fail on the base branch through. New failures, and ones with nothing to compare with, still block. When no check failed but the built-in judge wasn't sure about something the agent wrote, the result is "Needs review". That gives a warning; `needs-review: fail` blocks instead. The config file also takes `concurrency` (2) and `timeout` (10m).

## Outputs

`passed` (`true` or `false`), `pass-rate` (0 to 1), `needs-review` (`true` when someone should read a message) and `report` (path of the full results as JSON).

## Forks

GitHub doesn't give secrets to pull requests from forks or Dependabot, so the Action skips those with a notice instead of failing them.

---

This repository holds the built Action only. Documentation: [twinstack.dev/docs](https://twinstack.dev/docs). Twinstack is not affiliated with the vendors whose APIs it simulates.
