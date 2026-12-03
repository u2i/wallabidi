# Setup

Requires Elixir 1.18+ (1.18 on OTP 25–27; 1.19+ on OTP 28). Use `mix wallabidi.install` to download the browsers the drivers need (Chrome for Testing, Lightpanda, and the chromium-bidi Node deps) into `.browsers/`, or point the `WALLABIDI_*_PATH` env vars at existing binaries.

## Installation

```elixir
def deps do
  [{:wallabidi, "~> 0.4", runtime: false, only: :test}]
end
```

```elixir
# test/test_helper.exs
{:ok, _} = Application.ensure_all_started(:wallabidi)
```

## How browsers are managed

Wallabidi launches browsers directly — no chromedriver, Selenium server, or Docker container in the loop. `mix wallabidi.install` downloads everything the drivers need (Chrome for Testing, Lightpanda, and the chromium-bidi Node deps) into a single project-local `.browsers/` directory:

```
$ MIX_ENV=test mix wallabidi.install   # Chrome + Lightpanda + chromium-bidi → .browsers/
$ mix test
```

> `MIX_ENV=test` is required when wallabidi is in your `deps` as
> `only: :test` (the typical setup) — Mix only loads the task module
> in environments where wallabidi compiles. Plain `mix
> wallabidi.install` raises `task could not be found`, and the task
> won't appear in `mix help` either (that runs in `:dev`). Run it as
> `MIX_ENV=test mix wallabidi.install` (likewise `MIX_ENV=test mix help
> wallabidi.install` to see its docs).

Both browsers land in version-stamped subdirectories so multiple
versions coexist, and the resolved binary paths are recorded in
`.browsers/PATHS`:

```
.browsers/
  PATHS                                              # CHROME=… and LIGHTPANDA=…
  chrome/mac_arm-149.0.7827.54/…
  lightpanda/aarch64-macos-fork-2026-05-30/lightpanda-…
```

### Chrome

If a Chrome/Chromium (`google-chrome`, `chromium`, or `chromium-browser`) is on your PATH, Wallabidi launches it directly via CDP. `mix wallabidi.install` **prefers a pre-installed browser**: if it finds one on PATH it records that and skips the Chrome for Testing download (logging which binary it used); otherwise it downloads a pinned Chrome for Testing into `.browsers/`. Override the binary path with `WALLABIDI_CHROME_PATH` if Chrome lives somewhere unusual:

```bash
WALLABIDI_CHROME_PATH=/usr/bin/google-chrome-stable mix test
```

> **arm64 Linux:** Chrome for Testing has no arm64-Linux build, so
> `mix wallabidi.install` cannot download it there. Install a distro
> Chromium first (`apt-get install -y chromium`, or your distro's
> `chromium` / `chromium-browser` package) — wallabidi picks it up off
> PATH. If none is present on arm64 Linux the install errors out with this
> guidance rather than downloading an unusable binary.

When Chrome runs as a service in a Docker Compose stack, point Wallabidi at it with `WALLABIDI_CHROME_URL` (see [Remote Chrome](#remote-chrome-ci-docker) below).

### Lightpanda

The Lightpanda binary is provided by the [`lightpanda`](https://hex.pm/packages/lightpanda) dependency (the release tag is baked into that dep — bump it to upgrade). Binaries come from the official [`lightpanda-io/browser`](https://github.com/lightpanda-io/browser) releases; `~> 0.3.6` is the minimum supported version, as earlier releases downloaded from a fork. To use the Lightpanda driver, **add the dep to your own project** — it is not pulled in transitively:

```elixir
# mix.exs
{:lightpanda, "~> 0.3.6", only: :test}
```

`mix wallabidi.install` (and `mix wallabidi.install.lightpanda`) then downloads the binary into `.browsers/lightpanda/` alongside Chrome. Without the dep the Lightpanda install task is a no-op (it prints `Skipping Lightpanda (the lightpanda dep is not available)`) and the Lightpanda driver can't start. Override the binary path with `WALLABIDI_LIGHTPANDA_PATH` for Docker/CI images that already ship Lightpanda:

```bash
WALLABIDI_LIGHTPANDA_PATH=/opt/lightpanda/lightpanda mix test
```

If you don't run `mix wallabidi.install`, the `lightpanda` package falls back to downloading into `_build/` on first use.

The Lightpanda driver also works outside ExUnit — see the [Scraping guide](scraping.html) for using it to read pages from a script or Mix task.

### Remote Chrome (CI / Docker)

When Chrome runs as a service in your Docker Compose stack, point Wallabidi at it:

```bash
# .env or CI config — just the host:port, wallabidi handles the rest
WALLABIDI_CHROME_URL=chrome:9222
```

With a host and port, Wallabidi discovers the WebSocket URL via `/json/version`.
You can also supply a full browser-level `ws://` or `wss://` URL. Wallabidi uses
that URL directly, including its path and query string.

For hosted Chrome, set `WALLABIDI_CHROME_URL` from your CI secret store. Keep
URLs that grant browser access out of source control and logs. The
[Cloudbrowser connection guide](https://cloudbrowser.tv/docs/connections) shows
one example of a hosted CDP endpoint.

## CI (GitHub Actions)

```yaml
steps:
- uses: actions/checkout@v6
- uses: erlef/setup-beam@v1
  with:
    otp-version: 28.x
    elixir-version: 1.19.x
- uses: actions/setup-node@v4
  with:
    node-version: 20

- run: mix deps.get
- run: MIX_ENV=test mix wallabidi.install   # Chrome + Lightpanda + chromium-bidi → .browsers/
- run: mix test
```

`mix wallabidi.install` uses `npx @puppeteer/browsers install` to download
a pinned Chrome for Testing binary, plus the Lightpanda binary, into
`.browsers/`. To install just one browser, use `mix wallabidi.install.chrome`
or `mix wallabidi.install.lightpanda`. Cache the directory for faster
subsequent runs:

```yaml
- uses: actions/cache@v5
  with:
    path: .browsers
    key: ${{ runner.os }}-browsers-${{ hashFiles('.browsers/PATHS') }}
    restore-keys: ${{ runner.os }}-browsers-
```

### Running the suite across drivers

A plain `mix test` uses the [default driver ladder](readme.html#drivers):
each test runs on the *cheapest* driver that supports it (untagged →
LiveView, `@tag :headless` → Lightpanda, `@tag :browser` → Chrome). That's
the right default for local dev and a fast CI lane.

For thorough CI you often want the opposite: run every feature on **every
browser capable of running it** — e.g. exercise a `@tag :headless` test on
both Lightpanda *and* Chrome. ExUnit applies one driver per run, so this is
a small matrix of separate runs, not a single invocation. The mechanism:

- `@tag :headless` / `@tag :browser` declare each feature's *minimum*
  capability. **Excluding** the tiers a driver can't satisfy selects
  exactly what it can run — LiveView drops both, Lightpanda drops
  `:browser`, Chrome runs everything.
- `WALLABIDI_DRIVER=<driver>` pins the whole run to that driver (disabling
  the cheapest-driver ladder), so every selected test executes on it.

| Lane | Command |
|------|---------|
| Features on **LiveView** | `WALLABIDI_DRIVER=live_view mix test --exclude headless --exclude browser` |
| Features on **Lightpanda** | `WALLABIDI_DRIVER=lightpanda mix test --exclude browser` |
| Features on **Chrome (CDP)** | `WALLABIDI_DRIVER=chrome_cdp mix test` |
| Features on **Chrome (BiDi)** | `WALLABIDI_DRIVER=chrome mix test` |

> Use plain `--exclude`, **not** `--only feature`. ExUnit's `--only` /
> `--include` *overrides* excludes for any matching test, so
> `--only feature --exclude browser` would still run the browser features.
> Capability filtering only works through excludes.

These lanes also run your plain (non-feature) unit tests — which is
harmless (they start no browser) and gives untagged features coverage on
every driver. If you'd rather keep a separate, browser-free fast lane,
add one with `mix test --exclude feature` (the `feature` macro tags every
`use Wallabidi.Feature` test `:feature`):

| Lane | Command |
|------|---------|
| Unit only (no browser) | `mix test --exclude feature` |

As a GitHub Actions matrix — a fast unit lane plus one parallel job per
browser:

```yaml
jobs:
  unit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: erlef/setup-beam@v1
        with: { otp-version: 28.x, elixir-version: 1.19.x }
      - run: mix deps.get
      - run: mix test --exclude feature

  features:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        include:
          - driver: live_view
            exclude: "--exclude headless --exclude browser"
          - driver: lightpanda
            exclude: "--exclude browser"
          - driver: chrome_cdp
            exclude: ""
    steps:
      - uses: actions/checkout@v6
      - uses: erlef/setup-beam@v1
        with: { otp-version: 28.x, elixir-version: 1.19.x }
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: mix deps.get
      - run: MIX_ENV=test mix wallabidi.install
      - run: mix test ${{ matrix.exclude }}
        env:
          WALLABIDI_DRIVER: ${{ matrix.driver }}
```

### Environment variable overrides

For Docker-based CI or remote browsers:

| Variable | Purpose | Example |
|----------|---------|---------|
| `WALLABIDI_CHROME_URL` | Connect to remote Chrome (CDP) | `chrome:9222` |
| `WALLABIDI_CHROME_PATH` | Local Chrome binary override | `/usr/bin/google-chrome` |
| `WALLABIDI_LIGHTPANDA_PATH` | Local Lightpanda binary override | `/opt/lightpanda/lightpanda` |

If you have Chrome pre-installed on the runner (e.g. GitHub Actions' built-in
Chrome), set `WALLABIDI_CHROME_PATH` and skip `mix wallabidi.install`:

```yaml
- run: mix test
  env:
    WALLABIDI_CHROME_PATH: /usr/bin/google-chrome-stable
```

## When your app uses Wallabidi too

If your application drives a browser as part of what it *does* — scraping a
supplier site, rendering a PDF — then under `mix test` there are two
unrelated Wallabidi users in one VM: your test suite, and your app. They
need different settings, so keep them in separate namespaces:

```elixir
# config/test.exs

# your application's own browser use
config :wallabidi,
  driver: :lightpanda,
  base_url: "https://supplier.example.com",
  max_wait_time: 10_000

# your test suite's
config :wallabidi, :test,
  driver: :chrome_cdp,
  base_url: "http://localhost:4002",
  max_wait_time: 3_000
```

Which one applies is decided by the function you start the session with:

| | Reads | Use for |
|---|---|---|
| `Wallabidi.start_session/1` | `config :wallabidi` | your application's code |
| `Wallabidi.Test.start_session/1` | `config :wallabidi, :test` | your test suite |

`Wallabidi.Feature` calls the test one for you, so `feature` tests need no
change. Use `Wallabidi.Test.start_session/1` directly when you start
sessions by hand in a test.

Code under test then behaves exactly as it does in production — the suite's
`base_url` and timeouts don't reach it:

```elixir
defmodule MyApp.SupplierScraper do
  # gets config :wallabidi, in test and in prod alike
  def fetch, do: Wallabidi.start_session()
end
```

`config :wallabidi, :test` falls back to the top-level value for any key it
doesn't set, so a project whose only Wallabidi use is its test suite needs
neither namespace nor change.

## Phoenix

The default `:live_view` driver renders in-process and needs no HTTP
server. The moment any test uses a browser driver — `@tag :headless` /
`@tag :browser`, or a browser `:driver` — the endpoint must run a server
during tests and `base_url` must point at the port it actually binds:

```elixir
# config/test.exs
config :your_app, YourAppWeb.Endpoint,
  http: [ip: {127, 0, 0, 1}, port: 4002],
  url: [host: "localhost", port: 4002],   # see the port note below
  server: true

# test/test_helper.exs
Application.put_env(:wallabidi, :base_url, YourAppWeb.Endpoint.url())
```

> **Make `Endpoint.url()` match the bound port.** `Endpoint.url()`
> reflects the `:url` config (used for link generation), *not* the `http:`
> listener. A generated Phoenix app binds `http:` on `4002` but leaves
> `:url` defaulting to `4000`, so `base_url` ends up pointing at `4000`
> and every `visit/2` lands on a "connection refused" browser error page.
> A trivial smoke assertion like `assert_has(css("body"))` will even
> *pass* against that error page. Set `:url` to the same port as `http:`
> (above) so the two agree.

> **Watch out for `config/runtime.exs`.** Phoenix 1.8's generated
> `runtime.exs` sets the endpoint `http:` port from `PORT` (default
> `4000`) *outside* the `:prod` block, and `runtime.exs` loads **after**
> `config/test.exs` — so it silently overrides your test port back to
> `4000` while `:url` stays put, reproducing the connection-refused
> symptom above. Guard it so the test env keeps the port from
> `config/test.exs`:
>
> ```elixir
> # config/runtime.exs
> if config_env() != :test do
>   config :your_app, YourAppWeb.Endpoint,
>     http: [port: String.to_integer(System.get_env("PORT", "4000"))]
> end
> ```

### Build your JS assets for browser tests

A real-browser driver loads your app over HTTP and runs **your** JavaScript
— the LiveSocket your `app.js` creates is what connects the WebSocket and
drives every LiveView update (`phx-*` events, `stream_insert`, async
assigns). In `:dev` Phoenix's watchers rebuild assets live, so this Just
Works when you load a page by hand. **Under `mix test` nothing builds
them** — the generated `test` alias builds the database but not assets —
so the LiveView client never boots and dynamic content never appears
(while static, mount-rendered content does, which makes the failure
baffling).

Build assets as part of the test run by adding `assets.build` to your
`test` alias:

```elixir
# mix.exs
defp aliases do
  [
    test: ["ecto.create --quiet", "ecto.migrate --quiet", "assets.build", "test"]
    # ...
  ]
end
```

or run `MIX_ENV=test mix assets.build` before the suite in CI. If you
forget, wallabidi logs a warning the first time it visits a LiveView page
whose `window.liveSocket` never initialized, pointing back here.

## Test isolation

Browser tests need sandbox access propagated to every server-side process the
browser triggers (Ecto, Mimic, Mox, Cachex, FunWithFlags). See the
[Test Isolation guide](isolation.html) for the full `sandbox_case` /
`sandbox_shim` setup.
