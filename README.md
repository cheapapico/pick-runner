# pick-runner

A reusable GitHub Actions workflow that sends a job to one of your org's own Cheap API Club machines when one is free, and to the hosted runner you name when none is.

Your org's jobs only ever get your org's machines. The fleet trusts this workflow only as `cheapapico/pick-runner/.github/workflows/pick-runner.yml@main`. It refuses a fork, a copy in another repo, and any other branch, tag or commit, so a job that calls one of those goes to its hosted runner.

> The workflow file arrives through a reviewed pull request. Until `.github/workflows/pick-runner.yml` is on `main`, a call to it fails.

## Before you start

Your org needs the Cheap API Club GitHub App installed and its machines set up on the fleet site. The site's checklist for your org walks you through both.

## Allow the workflow in your org

GitHub runs a public reusable workflow from another org only when your org's Actions policy allows it.

1. In your org, open **Settings**, then **Actions**, then **General**.
2. Under **Policies**:
   - **Allow all actions and reusable workflows** needs nothing more.
   - **Allow *your org*, and select non-*your org*, actions and reusable workflows**: add `cheapapico/pick-runner/.github/workflows/pick-runner.yml@main` to the list of allowed actions and reusable workflows.
   - **Allow *your org* actions and reusable workflows** only, or **Disable actions**, blocks it. Switch to one of the two above.
3. If a repo has its own Actions policy, check it the same way under that repo's **Settings**.

## Call it

The job that calls the workflow must grant `id-token: write`. The workflow uses that permission to prove to the fleet which org and run is asking. Your build jobs don't need it.

```yaml
jobs:
  pick:
    permissions:
      id-token: write
    uses: cheapapico/pick-runner/.github/workflows/pick-runner.yml@main
    with:
      site: https://hooks.cheapapiclub.com
      os: linux
      fallback: ubuntu-latest

  build:
    needs: pick
    runs-on: ${{ fromJSON(needs.pick.outputs.runs_on) }}
    steps:
      - uses: actions/checkout@v4
      - run: make test
```

For several shards, ask for them all at once and run a matrix from the answer:

```yaml
jobs:
  pick:
    permissions:
      id-token: write
    uses: cheapapico/pick-runner/.github/workflows/pick-runner.yml@main
    with:
      site: https://hooks.cheapapiclub.com
      os: macos
      fallback: macos-15
      shards: 4

  test:
    needs: pick
    strategy:
      matrix: ${{ fromJSON(needs.pick.outputs.matrix) }}
    runs-on: ${{ matrix.runs_on }}
    steps:
      - uses: actions/checkout@v4
      - run: make test SHARD=${{ matrix.shard }}
```

Each shard runs on one of your org's machines or on `fallback`. Shards 1 to `fleet` are the ones that got a machine.

## Inputs

| Input | Required | Default | What it does |
| --- | --- | --- | --- |
| `site` | yes | | The fleet's address: `https://hooks.cheapapiclub.com`. |
| `fallback` | yes | | The hosted runner a shard runs on when no machine is free, as a label (`ubuntu-latest`) or a JSON list of labels. |
| `os` | no | empty (macOS) | The machine's OS: `macos` or `linux`. |
| `shards` | no | `1` | How many shards to find runners for. |
| `jobs` | no | `[]` | Other jobs that ask after the shards, as a JSON list of names. Each one that gets a machine finds its labels under its name in the `jobs` output. |
| `size` | no | empty (standard) | `large` for a job that runs much faster on a large machine. On Linux, a `large` job runs on no smaller slot. |
| `network` | no | empty | `fast` for a network-heavy job, such as one that notarizes and uploads. |
| `all_or_none` | no | `false` | Use your machines only when every shard gets one. |
| `min_fleet` | no | `1` | Use your machines only when at least this many shards get one. |
| `want_fleet` | no | `0` | Keep asking, for up to `wait_minutes`, until this many shards fit, then take whatever fits (at least `min_fleet`). |
| `pool_share` | no | `-1` (your org's setting) | Hold at most this share, from 0 to 1, of your org's machines for one run. `0` sets no limit. |
| `wait_minutes` | no | `-1` (your org's setting) | How long to keep asking while too few machines are free, at most 8. |
| `fall_back` | no | empty (your org's setting) | `true` sends a shard that got no machine to `fallback`. `false` makes it wait for one of your org's machines. |

Inputs left unset take your org's settings from the fleet site.

## Outputs

| Output | What it holds |
| --- | --- |
| `runs_on` | Shard 1's runs-on, as JSON. |
| `matrix` | `{"include": [{"shard": 1, "runs_on": …}, …]}` for every shard. |
| `fleet` | How many shards got one of your org's machines. |
| `fleet_matrix` | The same shape as `matrix`, with only the shards that got a machine. |
| `jobs` | `{"name": runs_on}` for each of the `jobs` that got a machine. |

## Turn it off

Set an Actions variable in the repo or org, and every shard goes to `fallback` at once:

- `PICK_RUNNER` set to `off` stops every ask.
- `PICK_RUNNER_MACOS` or `PICK_RUNNER_LINUX` set to `off` stops asks for that OS alone.

## When something fails

Any failure to reach the fleet sends the shards to `fallback`, so your CI keeps running. The pick job's log says how many shards went to your machines and why the rest didn't.

## Maintainers

Cheap API Club (the [cheapapico](https://github.com/cheapapico) org) maintains this repo. Every change to `main` goes through a pull request. Open an issue for questions or problems.

## License

[MIT](LICENSE)
