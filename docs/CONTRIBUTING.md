# Terraform Cloudflare Modules - `terraform-cloudflare-dns` Repository Contributing Guidelines

## Repository layout

The root manages DNS records, optional zone resources and load balancing. The five public submodules manage
account settings, DNS Firewall, internal views, monitor groups and zone transfers. The internal helper in
`modules/record-inputs/` handles record types.
Put runnable configurations in `examples/` and native tests in each module's `tests/`. Maintainer guidance lives in `docs/`
and CI, ownership and tool configuration live in `.github/`.

## Development checks

Install Terraform, OpenTofu, Bun, pre-commit, terraform-docs, and TFLint, then run
`pre-commit install` and `pre-commit run --all-files`. Stage any hook edits and repeat until two consecutive runs pass.
The hooks format Terraform, regenerate root and submodule documentation, validate configurations,
and check workflows, spelling, Markdown, and secrets. Shared configuration lives in `.github/linters/`.

CI covers Terraform 1.8.5/1.16.6 and OpenTofu 1.11.14/1.13.1.
These versions test module compatibility. Providers may use a different test matrix.
OpenTofu 1.8.8 can crash when mocking null nested attributes. CI verifies the installed engine version.
CI discovers directories from tracked files. Stage new files before checking discovery.

Run `terraform init -backend=false`, `terraform validate` and `terraform test` from the root and each public submodule.
Repeat with `tofu` in place of `terraform`. For example, run `terraform -chdir=modules/zone-transfers test`.
Initialize and validate all seven examples, `modules/record-inputs/`, every `tests/fixtures/unknown/` configuration
and the root's `tests/fixtures/content/` separately. Commit new tests so CI discovers their suites.
Use `tests/*.tftest.hcl` for native test cases and `tests/setup/main.tf` for shared setup.
Follow the [Terraform testing tutorial][testing_tutorial].
Mock the `cloudflare` provider so tests run without cloud credentials or live infrastructure.
The provider executable needs a working local plugin socket.
Check load balancer references, ordered steering rules, explicit empty values and unknown IDs.
For public submodules, cover configuration, outputs, disabling, account checks and computed inputs.
Include transfer references and account overrides.
Assert observable behavior and compatibility guarantees instead of repeating implementation details.

### Generated documentation

Regenerate the [root report](SCHEMA.md) and each public submodule's `docs/SCHEMA.md` when providers or module interfaces change.
Use the engine and provider versions recorded in each report's provenance.
Run these commands from the repository root after initialization.

```sh
terraform-docs -c .github/linters/.terraform-docs.yml .
formr schema . -o docs/SCHEMA.md
formr check . --report docs/SCHEMA.md
for name in account-settings dns-firewall internal-views monitor-groups zone-transfers; do
  terraform-docs -c .github/linters/.terraform-docs.yml "modules/$name"
  formr schema "modules/$name" -o "modules/$name/docs/SCHEMA.md"
  formr check "modules/$name" --report "modules/$name/docs/SCHEMA.md"
done
terraform-docs -c .github/linters/.terraform-docs.yml modules/record-inputs
```

Formr's default policy checks for a complete inventory and unresolved analysis. Strict interface checks and
exception annotations are still unavailable. Review mappings and defaults yourself. A passing check cannot
tell you whether an omission is intentional. Document ownership and omissions in [ARCHITECTURE.md](ARCHITECTURE.md).

Keep provider configuration in the calling root. Let the provider assign resource IDs and other computed attributes.

Formr controls report layout. CI and pre-commit exclude the reports from Markdown lint.
To reuse a `terraform providers schema -json` snapshot without starting the provider, append
`--schema-file secrets/schema.json` to the Formr commands. Keep snapshots and credentials in the
ignored `secrets/` directory. Formr warns when engine or provider versions are missing.

Keep handwritten Markdown within the line-length limit. Review added, removed and changed provider fields.
Compare typed inputs and whole-object outputs with the [documented omissions](ARCHITECTURE.md#left-out).
Keep removed fields out of the interface. Identify preferred replacements for deprecated settings that remain configurable.

The root and account settings reports record Terraform 1.17.3 and Cloudflare 5.30.0.
Regenerate the other four submodule reports with engine and provider versions before publication.
The reports include all configurable zone, DNSSEC and zone settings fields and all configurable fields of
the five public submodules. Check the resource mappings independently of the generated inventory.

Formr marks DNSSEC, zone DNS settings and the account settings result as unused because it cannot trace
`one(...)`. The outputs return complete objects. Test their values and null behavior when unmanaged.
Review record names and defaults through `modules/record-inputs/variables.tf` and the public validation
before normalization. The `data.flags` input is a string. Check conversion to numbers for CAA and DNSKEY
and preservation of strings for NAPTR.

## Live acceptance

In a dedicated test zone, create DNS records, check a second no-change plan, update content,
clear comments and tags, and test removal. Cover A, AAAA, TXT, CAA, SRV and NAPTR records with
both numeric and textual flags. Verify that the [v1 migration](UPGRADING.md#from-v1-to-v2) preserves
record IDs without replacement. Mocks cannot verify live API behavior or account entitlements.

Create a load balancer, pools and monitors for a test hostname. Verify health checks, regional DNS answers,
failover, a second no-change plan and deletion behavior. In a dedicated account, exercise creation,
updates, a second no-change plan and removal for account settings, DNS Firewall, internal views and monitor groups.
Use test zones to check transfers, including AXFR/IXFR, NOTIFY, TSIG authentication, SOA progression
and a second no-change plan.

## Documentation style

Use a plain Markdown title, a short purpose statement, Usage, Examples, and module-specific
configuration/lifecycle notes, followed by generated reference tables and Contributing, Authors,
and License. Avoid images, badges, HTML headers, and generated HTML anchors in READMEs.

Usage must be a small, complete module configuration that differs from the basic example. Declare
required inputs and referenced resources; do not use ellipses or undefined references. Avoid routine
provider setup tutorials. Explain provider configuration only when a non-obvious provider or unusual
connection settings are essential. Keep provider blocks in example `versions.tf` files.

Describe use cases instead of recipes for unrelated applications. The full example must show every
input and nested field, with alternatives and prerequisites explained. Use separate configurations
where settings are mutually exclusive or installation stages require separate plans. Keep examples
runnable; do not combine incompatible settings just to list them.

## Continuous integration and releases

Testing and Super-Linter run independently on pushes and pull requests targeting `main` or `next`.
Both also support manual dispatch. Testing runs the full pre-commit gate and TFLint before the engine matrix.
After its own checks pass on a push, it dispatches the standalone Release workflow with the tested SHA.
Super-Linter does not gate that dispatch. Release rejects a tested SHA if the branch has advanced.

All workflows default to zero token permissions; jobs receive only the permissions they need.
Actions are pinned to commit SHAs. Renovate configuration is in `.github/renovate.json`.
Releases use the repository's `GITHUB_TOKEN`; no personal access token is required.
Manual Release runs may omit the SHA to release the selected branch head; use a tested SHA when possible.

semantic-release uses `.releaserc` and conventional commits to publish release notes, tags,
and the changelog. Configure repository rules to allow its authorized release writes.
The selected branch must contain a version tag. Include tests for changes to module behavior.

Document changes to engine and provider requirements, inputs, defaults, outputs, map keys and resource
addresses in the [upgrade guide][upgrading]. Explain replacements and provide `moved` blocks or explicit
migration steps when addresses change. Keep resource names and keys stable where possible.

Keep the original `v1.0.0` and `v2.0.0` tags. Features on `main` can postdate the latest release.
Document the release or explicit revision that contains each feature. Check the README version and complete
provider checks and the disposable-zone migration before publishing. Verify that the target version of
`terraform-cloudflare-modules/dns/cloudflare` installs in a fresh root configuration. Registry publication is
separate from a GitHub release. The Registry can also index historical semantic version tags.

## ℹ️ Commit Message Format

Follow [Conventional Commits][conventional_commits]. Start the body with objective bullet points and wrap every line at 72 columns.

```text
<type>(<scope>): <summary>

- <objective change>
- <objective change>

<one objective paragraph: why the change was needed>

Fixes #<issue>
BREAKING CHANGE: <what breaks and how to migrate>
```

### Header

The scope is optional. Use a lowercase type and an imperative, lowercase summary with no trailing period.

| Type       | Use                                  |
| ---------- | ------------------------------------ |
| `feat`     | A new feature                        |
| `fix`      | A bug fix                            |
| `docs`     | Documentation only                   |
| `refactor` | A change that neither fixes nor adds |
| `test`     | Tests only                           |
| `build`    | The build system or dependencies     |
| `ci`       | The CI configuration                 |
| `chore`    | Anything else that does not release  |

A `feat` commit releases a minor version and a `fix` commit releases a patch. Breaking changes release a major version.
Split mixed work into separate commits.

### Scopes

| Scope                  | Covers                                                 |
| ---------------------- | ------------------------------------------------------ |
| `modules`, `module/*`  | Root module, shared interfaces or a named child module |
| `example`, `example/*` | Examples or one named example                          |
| `tests`, `tests/*`     | Test suite or one subject                              |
| `actions`              | Workflows, hooks and dependency updates                |
| `docs`                 | Repository documentation                               |

### Body

A body is required for every type except `docs`. Use at least 20 characters. The bullets state what changed and the closing
paragraph states why. Neither narrates how the change was found.

### Footer

Footers hold only `Fixes #<issue>` and `Closes #<issue>` references and `BREAKING CHANGE: <what breaks and how to migrate>`.

### Reverts

Use `revert:` followed by the original header. Include `This reverts commit <SHA>` and explain the reason in the body.

<!-- INTERNAL REFERENCES -->

<!-- File references -->

[upgrading]: UPGRADING.md

<!-- Third-party -->

[testing_tutorial]: https://developer.hashicorp.com/terraform/tutorials/configuration-language/test
[conventional_commits]: https://www.conventionalcommits.org/en/v1.0.0/
