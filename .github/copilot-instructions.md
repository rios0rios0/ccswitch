# ccswitch — AI assistant instructions

## Purpose

`ccswitch` monitors Claude Code usage and rotates between enrolled backup Claude accounts when the
active account is exhausted. It swaps the `claudeAiOauth` block of Claude Code's credential store —
`~/.claude/.credentials.json` on Linux/Windows, the login keychain on macOS — so Claude Code
authenticates as the next account on its next launch. It rotates the ChatGPT sign-ins of the OpenAI
Codex CLI the same way, swapping the `tokens` of `~/.codex/auth.json`; each provider's accounts rotate
only among themselves.

## Architecture

Clean Architecture with a strict domain / infrastructure split:

- `internal/domain/entities` — pure model: `Account`, `Store`, `Settings`, `Usage`, `Limit`,
  `RotationState`, `Config`, `OAuthCredentials`, `AccountIdentity`, `Provider` (Claude or Codex, with
  a profile map of what tells them apart). No infrastructure imports.
- `internal/domain/commands` — application logic: `EnrollAccountCommand`, `ListAccountsCommand`,
  `GetAccountCommand` (`show`), `UpdateAccountCommand`, `DeleteAccountsCommand` (`remove`),
  `ReorderAccountsCommand`, `StatusCommand`, `UseAccountCommand`, `UnpinAccountCommand` (`unpin`),
  `RotateAccountCommand`, `EnsureActiveCommand`, `CheckCapacityCommand` (`capacity`),
  `SetThresholdCommand`, `MonitorCommand`, `SelfUpdateCommand` (`self-update`). Each takes ports and exposes `Execute` (or `Run`/`Tick` for the daemon). A `Pool`
  bundles one provider's ports; `ListAccountsCommand`, `StatusCommand`, `UnpinAccountCommand`,
  `SetThresholdCommand` and `MonitorCommand` take one per provider through `WithPool`, and the rest
  act on one pool.
- `internal/domain/repositories` — ports: `AccountsRepository`, `CredentialsRepository`,
  `UsageRepository`, `TokensRepository`, `SessionsRepository`, `SelfUpdateRepository`.
- `internal/infrastructure/repositories` — adapters: `JSONAccountsRepository` (atomic 0600 store),
  `FileCredentialsRepository` (swaps `.credentials.json`), `KeychainCredentialsRepository` (swaps the
  macOS `Claude Code-credentials` keychain item via `security`) — both patch `oauthAccount` in
  `~/.claude.json` through the shared `claudeStateFile` — `AnthropicUsageRepository`
  (`GET /api/oauth/usage`), `AnthropicTokensRepository` (OAuth refresh), `CodexCredentialsRepository`
  (swaps the ChatGPT sign-in in Codex's `auth.json`), `OpenAIUsageRepository` (`GET
  /backend-api/wham/usage`), `OpenAITokensRepository` (OpenAI OAuth refresh), `ProcSessionsRepository`
  (scans `/proc` for a running `claude` or `codex`), `PSSessionsRepository` (reads the macOS process
  table), `ToolhelpSessionsRepository` (walks a Windows ToolHelp32 snapshot for `claude.exe` or
  `codex.exe`),
  `CliforgeSelfUpdateRepository` (checks for and installs GitHub releases through the shared
  `cliforge` library, verifying each release's checksums and build provenance before installing
  it: `selfUpdateAttestation`, `CCSWITCH_ATTESTATION`; `install.sh` verifies the same way, its
  `SIGNER_WORKFLOW` and `BUNDLED_SINCE` held to `selfUpdateAttestation` by a test).
- `internal/infrastructure/controllers` — cobra wiring (`NewRootCommand`), including the root's
  `--verbose`/`--version`/`--provider` flags, the passive update check its `PersistentPreRun` runs,
  the per-provider pools `newDeps` builds, and the resolution of the provider an email names
  (`provider_selection.go`).
- `internal/infrastructure/services` — `DaemonService` (pidfile + detached self-exec).

## Invariants

- **A refresh must preserve the credential document, never rebuild it.** The token endpoint answers
  a refresh with the new pair, `expires_in`, `scope` and — only when it rotated one —
  `refresh_token_expires_in`; it never restates `subscriptionType` or `rateLimitTier`. Claude Code
  will not persist its own later refresh of a credential set whose `scopes` omit `user:inference`,
  classifying it as not-claude.ai, so a rebuilt document goes stale on disk, `invalid_grant`s, and
  is blanked — the logout. `TokensRepository.Refresh` takes the whole `OAuthCredentials` so it can
  name the scopes it wants, and merges through `OAuthCredentials.WithRefreshed`.
- **Every enrolled account is polled, not only the active one.** Refresh tokens rotate on every use
  and expire in weeks, so an untouched backup goes stale in the store and installing it hands Claude
  Code a token the server has forgotten. Backups poll on `backupPollInterval` rather than every tick
  because the usage endpoint rate-limits, but one whose token is expired or whose scopes are missing
  is polled at once — it is the account the next rotation installs.
- **Each provider's accounts rotate only among themselves, in a store file of their own.** Claude's
  accounts and the shared `Settings` stay in `store.json`; Codex's live in `store.codex.json` through
  `JSONAccountsRepository.ForProvider`, which reads the settings from the main store and never writes
  them. Never add a provider as a key of `store.json`: an older ccswitch — a daemon still running the
  previous binary — rewrites it with only the keys it knows and would erase the new provider's
  accounts. `Store.Provider` is set by the loading repository, never persisted, and its zero value is
  Claude. Per-provider behavior and wording go through `entities.Provider`, so Claude's text stays
  byte-for-byte what it was.
- **The scope invariant is Claude's alone.** Commands use `store.Provider.Degraded(creds)`, never
  `creds.Degraded()`: a Codex sign-in names no Claude scope, and treating it as degraded would spend a
  refresh token on every poll.
- **A Codex sign-in needs its ID token; an API-key sign-in is never replaced.** Codex cannot load an
  `auth.json` without a parseable ID token, so `CodexCredentialsRepository.Write` refuses credentials
  lacking one and `WithRefreshed` carries `IDToken`/`AccountID` across refreshes. The write is a
  read-modify-write that keeps every other key; a non-ChatGPT sign-in answers `ErrCodexNotChatGPT` and
  is never overwritten. The OpenAI token adapter refuses a refresh answered without an access token.
- **Codex's usage is limits only.** Its windows depend on the plan (a free plan has one 30-day window),
  so the adapter sets `Usage.LimitsOnly` and names windows by length; only the main limit's windows are
  active, code-review and per-model limits are listed but never rotate an account, and `allowed:
  false` sets `Usage.Blocked`, which exhausts the account whatever the threshold.
- **Never capture blank credentials.** On `invalid_grant` Claude Code empties `claudeAiOauth` in
  place instead of removing it; capturing that replaces the account's last good tokens with the
  marker saying they are gone and flips it to `LongLived`. Guard captures with
  `OAuthCredentials.Blank()` — a long-lived token still has an access token and is not blank.
- **Writing `.credentials.json` is a read-modify-write, exactly like the keychain item.** It holds
  `mcpOAuth` and `designOauth` beside `claudeAiOauth`, so marshalling only `claudeAiOauth` over it
  signs the user out of every authenticated MCP server on every rotation.
- **Exhaustion is decided by the utilization percentage alone.** The endpoint's `severity` is a
  display band, not a ceiling — `critical` from about 95% with `locked_reason` still null — so
  treating it as exhaustion would cap every threshold at the point the warning fires. The only other
  trigger is a refusal (`Usage.Blocked`, from Codex's `allowed: false`), since requests then fail.
  Nor is Claude's percentage a refusal at the top: readings are whole percentages that stop at 100,
  with `locked_reason` null even once requests are refused, so an account read at 100% may still be
  served — two accounts can give identical 100% replies while one is refused and one served.
- **The threshold comes from the store unless `--threshold` was named.** `ccswitch threshold`
  persists it so the daemon retunes without a restart, which is why `daemonArgs` must not bake
  `--threshold` in unless the caller passed it. Resolve through
  `Config.ResolveThreshold(store.Settings)`, never `Config.Threshold` directly.
- **Match accounts by identity, never by refresh token.** The server rotates the refresh token on
  every refresh, so `OAuthCredentials.SameAccountAs` is only a positive signal — a false result does
  not mean "different account". Use `Store.MatchAccount`, which resolves by `accountUuid`/`email`
  and falls back to the refresh token only when no identity is available. Getting this wrong pins
  the store to a rotated-away token (401 on every refresh) and makes `ensure` clobber good
  credentials with stale ones. A Codex account's `AccountUUID` is its seat,
  `<chatgpt_user_id>__<chatgpt_account_id>` (Codex's `chatgpt_account_user_id`), since workspace
  members share the account id.
- **Six targets are released, so platform code must compile for all of them.** OS-specific code
  sits behind `//go:build` constraints (`detachAttrs`/`processAlive` in `services`; the darwin- and
  windows-only keychain, `ps` and ToolHelp adapters in `repositories`;
  `newSessionsRepository`/`newCredentialsRepository` and `consoleStyle`, which switches a Windows
  console into virtual terminal processing for colors, in `controllers`, including `_other.go`
  fallbacks); nothing else branches on the OS. `make cross-compile` type-checks
  linux/darwin/windows × amd64/arm64 and the workflow runs the same six targets, in one job, on every
  pull request — a compile error on any one target (such as `Setsid`, absent on Windows) fails the
  whole release. Note that `make lint` only covers
  the host OS, so run it with `GOOS=darwin` / `GOOS=windows` after touching platform-specific code.
  The workflow also runs every test on Windows (`tests > test:windows`); a test of something Windows
  lacks, such as Unix mode bits, goes in a `_unix_test.go` file behind `//go:build !windows`.
- **On macOS the keychain is the only credential store that matters, and writing it is a
  read-modify-write.** The generic-password item `Claude Code-credentials` wins whenever it is
  readable and `.credentials.json` is consulted only when the keychain returns nothing, so writing
  that file is a no-op there. The item is one JSON document holding `claudeAiOauth` **and**
  `mcpOAuth` (every authenticated MCP server's tokens): merge into the stored document, refuse to
  write when it cannot be read or parsed, and read the item back to confirm — `security -i` silently
  truncates command lines over `securityStdinLimit` (4032), which is why larger payloads go through
  argv. Only `ErrKeychainItemNotFound` (exit status 44) means absence; treating any failed read as
  absence erases the `mcpOAuth` tokens this guards.
- **The Claude desktop app is not a Claude Code session.** It runs as
  `Claude.app/Contents/MacOS/Claude`, whose base name matches the CLI's under the case-insensitive
  `matchesProcess` compare, so `PSSessionsRepository` skips executables inside `.app` bundles.
  Counting it would hold `Running()` permanently true and silently disable rotation. Each provider
  has its own probe: a running `codex` (an editor's `codex app-server` included) defers only Codex's
  switches.
- **Plain output never changes with the styling.** `list` and `show` decorate themselves (meters,
  columns, colors) only as `Config.Output` says; `PersistentPreRun` resolves it through `outputStyle`,
  in this order: `--color`, `FORCE_COLOR` (forces; `0`/`false` drop), `NO_COLOR` (drops),
  `CLICOLOR_FORCE` (forces), `CLICOLOR=0`/`TERM=dumb` (drop), then whether stdout is a character
  device — each variable ranked as its own specification has it. The zero `palette` is the plain style
  and prints the pre-styling lines byte for byte, because pipes and scripts read them. Providers are
  named above their accounts (logo and brand tone on a terminal, bare name when plain); plain output
  names them only once a non-Claude account is enrolled (`namesProviders`), so a Claude-only store
  prints exactly what it always has. The label column widens per account to fit a model's limit. Pad before
  painting (`fmt` widths count escape codes), color figures through `Reading.Spent` so a red figure is
  exactly one that exhausts an active limit, and keep the decorated figure and meter rounding down, as
  Claude Code's `/usage` does.
- **Long-lived tokens (`claude setup-token`) cannot be polled.** They are minted without the
  `user:profile` scope that `/api/oauth/usage` requires, so they return 403. Such accounts are
  flagged `LongLived` (and detected by an absent refresh token, which also covers stores written
  before the flag existed); `Account.SupportsUsagePolling` gates polling and automatic selection.
- **Priority is `Account.Order`, and every change keeps it contiguous from 0.** `Store.Move`,
  `Store.Reorder` and `Store.Remove` renumber in place, so pointers into `Store.Accounts` stay valid;
  the CLI counts positions from 1 (`Store.Position`, `entities.ParsePriority`). Reordering touches no
  credentials — the monitor reloads the store every tick — and `selectTarget` compares `Order` values,
  so they must never tie. A removed or missing current account is replaced through `Store.Successor`,
  which never picks a long-lived account.
- **An account picked by hand stays until it is exhausted.** `use` and `rotate` pin the account they
  install (`RotationState.Pin`); `reconcile` keeps a pinned account active while it has capacity,
  whatever `selectTarget` prefers, and releases the pin once a poll finds it exhausted. Without it,
  `--prefer-primary` would move every pick back to the primary on the next tick, and the shell
  wrapper's `ensure` would install it on the next launch. An account picked while it already reads exhausted is
  held through that exhaustion, since the pick overrules a reading that cannot tell a served account
  at its limit from a refused one: `Pin` records the marker as `RotationState.PinnedThrough`,
  `reconcile` keeps the pin while `Store.PinHolds` says so — through repeated readings and failed
  polls alike — until that time passes or a poll finds the account recovered (`ClearExhausted` drops
  the hold), and `Store.Capacity` reports capacity meanwhile. A refusal (`Usage.Blocked`) is never
  held through. A pin names the current account or nothing: every policy switch goes through
  `RotationState.Select`, which releases it, and `Store.Remove` drops a pin on the removed account
  — never assign `Rotation.CurrentEmail` directly. A long-lived account's pin
  lasts until a person picks again or runs `unpin`, which re-applies the policy through a monitor
  tick, as `threshold` does.
- **A refresh must be published back to the credential store.** ccswitch and Claude Code share one
  refresh token, and the server rotates it on every refresh — whoever refreshes second with the old
  token gets `invalid_grant`. Keeping a refreshed pair only in the ccswitch store therefore logs
  Claude Code out — and Codex likewise, whose token endpoint refuses a reused refresh token. The shared `publishRefreshed` helper writes it back whenever the credential store
  still holds the pair the refresh consumed; that guard is what keeps it from overwriting a different
  account's credentials. It is used by `monitor`, `list` and `status` alike — every command that
  polls usage can spend the refresh token.
- **The passive update check stays off the commands nobody watches.** cliforge counts a day as
  checked only once a background lookup has answered, and starts at most five lookups a day.
  `ensure` and `capacity` (run before every `claude` launch, promised no network), `monitor` (the daemon, whose
  answered lookup would mark the day with the notice only in its log file) and `completion` and
  `__complete` (run on every shell start and TAB press) would use those lookups where no notice is
  read, so `checksForUpdates` exempts them along with `version`, `self-update` and `help`, judging a
  command by its ancestor directly under the root.
- **`capacity` answers with exit status 3, and only from the store.** The shell integration acts on
  "no enrolled account has capacity", so only `commands.ErrNoCapacity` maps to `noCapacityExitCode`
  in `controllers.ExitCode`; every failure exits 1 and a panic 2. It reads the exhaustion markers the
  monitor recorded and never polls, refreshes or touches credentials, since it runs before every
  launch. When ccswitch cannot tell, `Store.Capacity` reports capacity.
- **`self-update` cannot update a running daemon.** The daemon keeps running the binary it started
  from and `--ensure-daemon` leaves a live one be, so after an install `self-update` names the
  daemon's pid for the user to stop. An install is detected with `os.SameFile` on the executable
  before and after, since cliforge reports success the same way for an install, a dry run, an
  up-to-date binary and a declined prompt. The "before" side comes from `File.Stat` on an open
  handle: on Windows `os.Stat` reads the identity only when it is compared, after the new binary has
  taken the path, which would make every install read as none.

## Key external contracts

- Usage: `GET https://api.anthropic.com/api/oauth/usage` with `Authorization: Bearer <accessToken>`
  and `anthropic-beta: oauth-2025-04-20`. Returns `five_hour`/`seven_day` utilization (0-100) and a
  `limits[]` array with `percent`/`severity`/`is_active`/`resets_at`.
- Refresh: `POST https://platform.claude.com/v1/oauth/token` with `grant_type=refresh_token`, the
  refresh token, and Claude Code's public `client_id`.
- Codex usage: `GET https://chatgpt.com/backend-api/wham/usage` with `Authorization: Bearer
  <accessToken>` and `ChatGPT-Account-Id` (read out of the access token). Returns `plan_type`,
  `rate_limit` (`allowed`, `limit_reached`, `primary_window`/`secondary_window` with `used_percent`,
  `limit_window_seconds`, `reset_at`), `code_review_rate_limit` and `additional_rate_limits[]`.
- Codex refresh: `POST https://auth.openai.com/oauth/token` with a JSON body of `client_id` (the Codex
  CLI's public one), `grant_type=refresh_token` and the refresh token; answers `access_token`,
  `refresh_token` and, only when it minted one, `id_token`.

## Commands

```bash
make build   # build to bin/ccswitch
make lint    # golangci-lint (very strict; see pipelines .golangci.yml)
make test    # unit + integration tests (single test: go test ./internal/domain/entities/ -run TestStoreMatchAccount)
make sast    # security scanners
make cross-compile  # go vet for all six released OS/arch targets
```

## Conventions

- Logging uses Logrus aliased as `logger`; user-facing output goes to `os.Stdout`/`os.Stderr` with a
  `[ccswitch]` prefix. Log colors are not forced, because the daemon logs to a file. The colors of
  `list` and `show` come from `palette` and keep to the sixteen theme colors plus faint, with bold on
  red only (bold-as-bright terminals wash bright green, yellow and cyan out on light backgrounds).
  `-v`/`--verbose` and `DEBUG=true` turn on debug logging, and `daemonArgs` passes `--verbose` (and
  `--codex-home`) on to the daemon. The brand tones are bright red for Claude (Claude Code's own
  sixteen-color logo color) and magenta for Codex (its style guide's color), never bold.
- Tests live in external `_test` packages with `// given/when/then` blocks and carry no build tags
  beyond the OS constraints platform tests need (`//go:build !windows`, `darwin`, `windows`).
  No mocking library — use `test/doubles`; HTTP adapters are tested against a real `httptest.NewServer`.
- All persistence is atomic (temp file + rename) and owner-only (0600).

<!-- chlog:start -->
## Changelog (chlog) — MANDATORY

If the repository you are working in uses chlog (a `.chlog.yaml` or `.chlog.yml`
config file, or a `.changes/` directory, exists at the project root), the
following is binding and ALWAYS applies: whenever you make ANY change, you MUST
create a changelog fragment as part of the same change — automatically, without
being asked, before committing.

- Do NOT edit CHANGELOG.md directly; it is generated from fragments.
- Create the fragment with:
  `chlog new --kind <Kind> --body '<past-tense description>'`
- Write an apostrophe inside the single-quoted body as `'\''`.
- Valid kinds: Added, Changed, Deprecated, Removed, Fixed, Security
- Choose the kind that best matches the change (e.g., new feature → Added,
  bug fix → Fixed, behavior change → Changed, removal → Removed, security fix → Security).
- If the change is backward-INCOMPATIBLE with the public API (a breaking
  change), you MUST add the `--breaking` flag:
  `chlog new --kind <Kind> --breaking --body '<past-tense description>'`.
  This is the ONLY thing that triggers a major version bump — the kind alone
  never does (per SemVer, major = incompatible change). When unsure whether a
  change breaks compatibility, ask the user instead of guessing.
- Fragments are YAML files in `.changes/unreleased/`; stage them with your commit.
- `chlog check` fails the build when a fragment is missing — never skip it.
<!-- chlog:end -->
