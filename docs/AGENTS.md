# AGENTS.md - `terraform-cloudflare-dns`

`terraform-cloudflare-dns` manages records in one Cloudflare zone. It can also manage the zone, DNSSEC, DNS settings and load balancing.
The repository is MIT licensed.
See `docs/CONTRIBUTING.md` for the development and release process.

## Repository tasks

Run these commands from the module root. Use the same engine for initialization, validation and testing.
Repeat the engine checks with `tofu` in place of `terraform`. Initialize, validate and test the five public submodules separately.
Initialize and validate `modules/record-inputs/`, all seven examples and each configuration under `tests/fixtures/` in the root and submodules.

| Task                         | Command                                                   |
| ---------------------------- | --------------------------------------------------------- |
| Check formatting             | `terraform fmt -check -recursive`                         |
| Initialize without a backend | `terraform init -backend=false -input=false`              |
| Validate the configuration   | `terraform validate`                                      |
| Run native tests             | `terraform test`                                          |
| Update the README tables     | `terraform-docs -c .github/linters/.terraform-docs.yml .` |
| Full gate before a commit    | `pre-commit run --all-files`                              |

For each child module, replace the final `.` in the README command with its directory, for example `modules/record-inputs`.
Run the full gate before every commit and run it again after a hook modifies files, until two runs in a row are clean.

## Conventions

- Edit this file, `docs/AGENTS.md`. The root `AGENTS.md` is a symbolic link to it.
- Commits are Conventional Commits: a header, objective bullet points of the changes, one paragraph giving the reason, and footers only for `Fixes #<issue>`,
  `Closes #<issue>` and `BREAKING CHANGE:`. Lines wrap at 72 columns, and no message carries an AI co-author trailer. The scopes are listed in
  `docs/CONTRIBUTING.md`.
- Commit locally as you go. Never push, tag, release or publish without explicit authorization for that act.
- Ask before adding any dependency, with its version, license, transitive cost and the standard-library alternative.
- Documents describe the project as it is. Maintainer history and decision narratives do not belong in this repository.
- Keep the Registry README in plain Markdown. Include a self-contained Usage example and link runnable examples.
  Generate the reference tables and provider coverage as described under "Development checks" in `docs/CONTRIBUTING.md`. Never hand-edit their output.
- American English throughout.

## Readable code

A person has to be able to read and audit everything here.

- Write for the next reader. Plain beats clever, and nothing is abstracted before a second use needs it.
- One function does one thing, and its name says what. Nest at most three levels deep and return early.
- Comments explain why, not what.
- Keep changes small enough to review in one sitting. Nothing is merged until a person has read and understood it.
- Indent with two spaces in data, configuration, shell and web files, and with four in other programming languages. Use tabs only where a tool requires them.
- For everything else, follow the Google Style Guides, or the language's community standard where Google has none.

## Module interfaces and tests

- Use native HCL and HashiCorp's Terraform style guide. Keep provider configuration and credentials in the calling root.
  Each independently initialized fixture declares its engine requirements and provider sources.
- Keep record map keys stable. A list uses positional addresses such as `mail[0]`. Changing a scalar to a list requires a state move.
  Preserve the distinction between relative names and `full_name`, and between inline and inherited MX priorities.
- Keep ownership of zones, DNSSEC and zone settings independent. Turning off a creation flag can plan deletion.
  For an existing zone, select exactly one of `zone_id`, `zone_name` and `zone_filter`. A direct ID bypasses lookup.
- Keep map keys and creation flags known at plan time. Test computed IDs and preserve the order of failover pools.
  Give each shared resource one owner and pass its ID to other modules.
- Stage new Terraform files before testing directory discovery. Use native tests with a mocked `cloudflare` provider.
  Keep live acceptance separate and leave infrastructure changes to the owner.

## Security review rules

- No secret is accepted as a flag or passed as a process argument, and none is written to a log.
- TLS verification is never disabled to get past a failure.
- Downloaded executables are verified against a trusted hash or signature before they run; no code evaluates a constructed command string.
- Keep the zone transfer module's `tsig_keys` output sensitive. Use `tsig_key_ids` for references that need only IDs.
  Use synthetic secrets in fixtures. Protect state and keep state and lock files out of this module.
- Never quote anything from the gitignored `secrets/` directory in commits or issues.

## Layout

- The root handles zone selection, record validation, resource identity and load balancing. `modules/record-inputs/` normalizes record types.
- `modules/` also holds the public modules for account settings, DNS Firewall, internal views, monitor groups and zone transfers.
- `.github/` holds CI, linter settings, dependency updates, ownership and issue templates.
- `docs/` holds contributor and upgrade guidance, planned work, resource ownership in `ARCHITECTURE.md` and the generated `SCHEMA.md`. Each public submodule has its own report.
- `examples/basic/` and `examples/full/` cover the root. `examples/modules/` has one configuration per public submodule.
- The root and each public submodule have native tests and a `tests/fixtures/unknown/` configuration. The root also has `tests/fixtures/content/`.
