# Directory Update Log

## 2026-12-21

* **Update**: Bundle retargeted to **0.12.0** — [Package](orientation/package.md) requires `venusian-voyager/*` `^0.12.0`; [Require probe](playbooks/require-probe.md), [ProbeServiceProvider](components/service-provider.md), [ProbeCaster](components/probe-caster.md), [Companion provider](conventions/companion-provider.md) headings and versions; [0.10 import paths](traps/010-import-paths.md) — 0.12 keeps `about` in the full framework.

## 2026-10-28

* **Update**: Bundle retargeted to **0.11.0** — [Package](orientation/package.md) requires `venusian-voyager/*` `^0.11.0`, PHP `~8.4.27||^8.5.12`; [Require probe](playbooks/require-probe.md), [ProbeServiceProvider](components/service-provider.md), [ProbeCaster](components/probe-caster.md), [Companion provider](conventions/companion-provider.md) headings and versions; [0.10 import paths](traps/010-import-paths.md) — 0.11's `about` lives in the full framework, so probe adds no row.

## 2026-10-07

* **Update**: [ProbeServiceProvider](components/service-provider.md) — registers nothing when `isRocketRunning()`; About wording no longer claims 0.10 lacks `about`.

## 2026-09-30

* **Update**: Bundle retargeted to **0.10.0** — [Package](orientation/package.md) requires `venusian-voyager/*` `^0.10.0`; [ProbeServiceProvider](components/service-provider.md) without About, `registerSingleton`, ungated publish; [ProbeCommand](components/probe-command.md) `DataBindingException`; [Companion provider](conventions/companion-provider.md), [Require probe](playbooks/require-probe.md).
* **Update**: [ProbeCaster](components/probe-caster.md) — `castApplication` keyed on `FrameworkCore`, `signalsAreCached`; `castModel` for `Voyager\Database\Instrument\Model`.
* **Addition**: [0.10 import paths](traps/010-import-paths.md). [0.8 import paths](traps/08-import-paths.md) → `deprecated`.

## 2026-08-23

* **Update**: GitHub Actions Pest workflow (PHP 8.4/8.5) plus Dependabot for Actions; README tests badge points at `VenusianPHP/probe`.
* **Update**: Ported `laravel/tinker` tests to Pest v4 (`ClassAliasAutoloader`, `ProbeCaster`) with the tinker classmap fixtures.
* **Update**: Retargeted the bundle from `scrapyard-io/wrench` **0.7** to `venusian/probe` **0.8** — Wrench→Probe, ScrapyardIO→Venusian, Fabricate→Voyager, Workshop→computer, `$this->container`→`$this->app`. Concepts set `status: draft` pending human verification. Historical 0.7 import-path trap marked `deprecated`.

## 2026-08-07

* **Verification**: Angel marked all OKF concepts `status: stable` for 0.7.x publish prep (`verified` by `human:Angel Gonzalez (projectsaturnstudios)`). Index markers and AGENTS trust wording updated.
* **Update**: `WrenchServiceProvider::boot()` contributes to Workshop `about` — overrides Environment **Wrench Installed** from Core default `false`/`NO` to `true`/`YES` via `AboutCommand::add()`.
* **Update**: Applied 0.7 compatibility in source — `$this->container`, Nab `DeferrableProvider`, Chassis `BindingResolutionException`, HtmlString caster removed, Process caster untyped + `class_exists`, Machine caster drops `isLocal`, composer PHP/`branch-alias`/`suggest`, `WRENCH_TRUST_PROJECT`. App skeleton path-repo symlink for wrench.

* **Initialization**: Created OKF v0.2 bundle for `scrapyard-io/wrench` **0.7.0** — orientation, components (provider / command / caster / alias autoloader / config), companion-provider convention, pcntl + 0.7 import-path traps, require/use playbooks. All concepts `status: stable` pending human verification.
