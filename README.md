# @amplitude/developer-cli

CLI and developer artifacts for the [Amplitude Developer API](https://developer-api.amplitude.com).

`amp` manages Amplitude first-class platform primitives (projects, taxonomy, and
feature flags) via the Developer API.

## Coding agent setup

For general setup, ask your coding agent to run this from your app's repository,
using your project's region (`us` or `eu`):

```text
amp skills get integrating-amplitude --region <us|eu>
```

If `amp` isn't installed, use `npx @amplitude/developer-cli` in place of `amp`.

Read the complete skill through the final `<!-- END integrating-amplitude -->`
line before following it. Fetching skills and drafting a tracking plan don't
require sign-in or a project API key.

To start with a specific task, paste the matching prompt into your coding agent:

**Track your first event**

```text
Track one real Amplitude event in this app and check whether the project is receiving data.

Install `@amplitude/developer-cli` from npm if needed. Run `amp skills get first-event --region <us|eu>` using my project's region (ask if unknown). Read the complete skill and follow it.
```

**Plan and implement product events**

```text
Instrument product events in this app with Amplitude. Get my approval on the tracking plan before changing code or sending events.

Install `@amplitude/developer-cli` from npm if needed. Run `amp skills get instrumenting-events --region <us|eu>` using my project's region (ask if unknown). Read the complete skill and follow it.
```

## Related CLI

- `ampli` — instrumentation and typed SDK codegen

## Design tenets

These guide every change to the CLI (see [AGENTS.md](./AGENTS.md) for the full
version):

1. **Obvious by default.** The best surface needs no explanation — discoverable
   help, consistent verbs, safe defaults, and errors that tell you what to do
   next.
2. **Code is marketing.** This source is public; it is organized for clarity,
   with small single-purpose modules, familiar naming, and schema-validated
   inputs.
3. **Test the seams that matter.** Pure logic is unit tested and the
   safety-critical paths (auth precedence, destructive-action confirmation,
   credential permissions) are covered explicitly.
4. **Two readers: humans and agents.** Interactive output maximizes visibility
   and readability (tables, summaries); piped output is compact and lossless
   (minimal characters) so agents don't pay tokens for decoration.

## Install

```bash
npm install -g @amplitude/developer-cli
amp help
```

Or run without installing:

```bash
npx @amplitude/developer-cli help
```

## Authentication

Run `amp auth login` to authenticate via the OAuth device flow. Omit
`--profile` and the CLI targets the active profile, or `default` when none is
active. Picking a region stays explicit:

```bash
amp auth login --region us                       # device flow → "default" profile
amp auth status                                  # active credential, type, expiry
amp context
```

Profiles bind a credential to a region (its `base_url`), so an EU token can
never be sent to prod. Name one explicitly when you want more than one:

```bash
amp auth login --profile eu --region eu          # activates the EU profile
amp auth use prod                                 # switch back (no re-auth)
amp auth list                                     # * marks the active profile
amp logout --profile eu                           # remove one
amp logout --all                                   # remove every profile
```

A bare `amp auth login` re-authenticates the active profile in place. Profiles
are saved to `~/.amplitude/amp/credentials.json` (0600).

### Signup

Create an account with explicit inputs. By utilizing this command you agree to
the [Terms of Service](https://amplitude.com/terms) and acknowledge the
[Privacy Policy](https://amplitude.com/privacy) applies.

```bash
amp auth signup \
  --email alex@example.com \
  --full-name "Alex Morgan" \
  --region us \
  --accept-tos
```

`--non-interactive` skips browser interaction and waiting for authorization.
`--json` controls output format; piped output is compact JSON.

`--accept-tos` passes the Terms of Service and Privacy Policy URLs alongside
the signup request.

| Status              | Meaning                                                                                  | Exit |
| ------------------- | ---------------------------------------------------------------------------------------- | ---- |
| `authorized`        | Credentials saved; profile active. Tokens stay local.                                    | `0`  |
| `requires_auth`     | Browser authorization required. Challenge saved; use the returned polling command.       | `0`  |
| `needs_information` | Unfamiliar requirements returned with their complete schema and supported flag mappings. | `2`  |

Inspect `status` before issuing authenticated commands: exit `0` can mean
authorization is still required. The continuation includes a readable command
and an argument array:

```bash
amp auth login poll --profile default --json
```

See `amp auth login poll --help` for polling options.

Profiles follow login's rules: select `--profile`, otherwise the active profile,
otherwise `default`. Signup requires an explicit `--region`. Successful signup at the same
endpoint updates its identity. Changing its endpoint requires `--force`.
Existing credentials and activation
remain until authentication succeeds and the replacement is saved, including
when signup returns a pending challenge.

Prefer a Personal Access Token? `amp auth pat --with-token --region <us|eu>` reads a
PAT from stdin (or a masked prompt at a terminal) and saves it as a profile —
`--profile` optional (defaults to `default`), same force-explicit create rule,
same store. `--with-token` is required.

```bash
echo "$PAT" | amp auth pat --with-token --region us
```

For CI or a one-off shell, set a raw token — it overrides stored profiles:

```bash
export AMP_TOKEN=amp_...        # amp_… is treated as a PAT, anything else a bearer
```

`AMP_PROFILE` selects a stored profile by name; `amp auth token` prints the
active access token to stdout (`TOKEN=$(amp auth token)`).

## Examples

```bash
amp context
amp projects list
amp projects api-keys get --project <project_id>
amp events list --project <project_id> --limit 5
amp events create --project <project_id> --event-type my_event --display-name "My Event"
amp flags list --project <project_id> --limit 5
amp flags create --project <project_id> --key my-flag --name "My Flag"
amp flags get --project <project_id> --flag <flag_id>
amp flags archive --project <project_id> --flag <flag_id> --dry-run
amp guides list --project <project_id> --limit 10
amp surveys get --project <project_id> --survey <survey_id> --include-unpublished-changes
amp heatmaps click-map --project <project_id> --page-url https://example.com/pricing
amp zoning zone-metrics --project <project_id> --page-url https://example.com/pricing --metric click_rate_pageview
```

## Guide and survey translations

Read the draft with its translations first. Each variant's
`translation_status.sources` lists the keys to translate with their
default-locale text, and `missing` and `outdated` list what is left per locale:

```bash
amp guides get --project <project_id> --guide <guide_id> \
  --include-unpublished-changes --include-translations --json
```

Then send only the translations. Copy keys from `sources`; `null` clears a key
or a whole locale, and keys you leave out are kept:

```bash
amp guides update --project <project_id> --guide <guide_id> \
  --latest-version <latest_version> \
  --variants '[{"id": "<variant_id>", "translations": {
    "fr": {"steps[<step_id>].title": "Bienvenue"},
    "de": null
  }}]'
```

Translations can't be sent on create, and only existing steps and blocks can be
translated: create or edit the content first, then translate it.

## Project ingestion API key

Explore the project API-key commands with `amp projects api-keys --help`, or add
`--json` for structured help.

Retrieve a project's primary ingestion API key using your authenticated profile
or supplied token:

```bash
amp projects api-keys get
amp projects api-keys get --project 12345
amp projects api-keys get --project 12345 --json
AMPLITUDE_API_KEY="$(amp projects api-keys get --project 12345 --raw)"
```

At a terminal, the command shows the project name, ID, and full key. Piped output
is compact API JSON with the key at `data.api_key`; `--json` forces JSON in any
environment. `--raw` prints only the key followed by a newline and cannot be
combined with `--json`.

Supply a positive integer project ID. `--project-id` and `--project_id` are also
accepted. You can omit the selector when the organization has exactly one
non-deleted project; otherwise use `amp projects list` to find its ID.

Retrieval requires `projects:read` and permission to view the project's API key.
The command retrieves the designated project key without creating, rotating, or
saving it. Failures leave stdout empty and report the error on stderr.

## Smoke test

With a credential available (`amp auth login`, or `AMP_TOKEN` set):

```bash
pnpm smoke
```

See [docs/cli.md](./docs/cli.md) for the full smoke checklist and PAT scope notes.

## Terms and Conditions

By using the Developer CLI, you agree to the [Terms of Service](https://amplitude.com/terms)
and acknowledge that the [Amplitude Privacy Policy](https://amplitude.com/privacy),
[Google Privacy Policy](https://policies.google.com/privacy), and
[Google Terms of Service](https://policies.google.com/terms) apply. You also want to
receive emails with product tips, updates and offers, unless you opt out.
