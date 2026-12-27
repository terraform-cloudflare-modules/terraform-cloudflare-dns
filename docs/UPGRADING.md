# Upgrading `terraform-cloudflare-dns`

This module requires Terraform or OpenTofu `>= 1.8` and `cloudflare/cloudflare >= 5.29.0, < 6.0.0`.

## Before you upgrade

1. Back up the state of the root configuration that calls the module.
2. Commit its `.terraform.lock.hcl`. A child module's lock file does not constrain the root.
3. Change the module version in the root configuration.
4. Run `terraform init -upgrade` or `tofu init -upgrade`.
5. Run `terraform plan` or `tofu plan`. Review the plan and the lock file changes before applying anything.

Check property names against the [documented inputs](../README.md#inputs). Terraform can silently discard
unknown properties when converting a value to an object.

If you use `dns-record` v1, follow [the v1 migration](#from-v1-to-v2) before changing the module source
or installing Cloudflare v5. Complete that migration on v2 before moving to v3.
These upgrades and adoption procedures have not been tested against live Cloudflare state.

## From v2 to v3

v3 removes `foundation_dns` from `dns_settings` and from `settings.zone_defaults` of the account settings
submodule. It requires `cloudflare/cloudflare` 5.29.0 or later, the first release without this attribute.

Terraform ignores object attributes it does not know. A leftover `foundation_dns` therefore causes no error and
has no effect, so search your configuration for it before upgrading:

| v2                       | v3                                               |
| ------------------------ | ------------------------------------------------ |
| `foundation_dns = true`  | `nameservers = { type = "cloudflare.advanced" }` |
| `foundation_dns = false` | `nameservers = { type = "cloudflare.standard" }` |
| `foundation_dns = null`  | Remove the line                                  |

If `nameservers.type` is already set, keep it and only remove `foundation_dns`.
Resource addresses and state do not change. Run `terraform init -upgrade` and review the plan.

Stop if the plan would replace a resource or change the nameserver type you intend to keep.

## From v1 to v2

The v1 `dns-record` module became `terraform-cloudflare-dns` in v2. Its Registry address is `terraform-cloudflare-modules/dns/cloudflare`.
v2 changes both the public API and the Cloudflare provider major version. The old `v1.0.0` tag remains unchanged.

The source-address rename itself does not change resource addresses.
The change from `cloudflare_record.current` to `cloudflare_dns_record.this["key"]` does require state migration.

Native mocked tests do not exercise provider state conversion.

### 1. Prepare the existing configuration

Use Terraform >= 1.8 for provider-supported moves between resource types.
Verify migration with the engine you use. Terraform's version numbers do not establish OpenTofu migration support.

Back up the consumer's state and retain the current configuration and dependency lockfile.
Serialize migration with other state operations. Run the upgrade in the consuming root module, not this reusable module repository.

If the old Registry listing is unavailable, the unchanged v1 module remains available through Git:

```hcl
module "dns" {
  source = "git::https://github.com/terraform-cloudflare-modules/terraform-cloudflare-dns.git?ref=v1.0.0"

  domain           = "example.com"
  dns_record_name  = "www"
  dns_record_type  = "A"
  dns_record_value = "192.0.2.10"
  use_cf_proxy     = false
}
```

Keep the existing module label and any module `for_each` keys.

### 2. Apply the transitional v4 provider upgrades

Keep the v1 module configuration and explicitly select Cloudflare 4.52.5 in the root module:

```hcl
terraform {
  required_providers {
    cloudflare = {
      source  = "cloudflare/cloudflare"
      version = "= 4.52.5"
    }
  }
}
```

Run `terraform init -upgrade`, inspect the plan, and apply the transitional state updates.
Then repeat with 4.52.9, the latest v4 release reviewed for this migration.

This sequence accommodates the explicit 4.52.5 step in Cloudflare's
[migration guide](https://raw.githubusercontent.com/cloudflare/terraform-provider-cloudflare/v5.27.0/docs/guides/version-5-migration.md)
and the latest-v4 recommendation in its
[upgrade guide](https://raw.githubusercontent.com/cloudflare/terraform-provider-cloudflare/v5.27.0/docs/guides/version-5-upgrade.md).
Do not downgrade a workspace already beyond a particular step.

### 3. Change the module API and provider together

Use the v2 release for this migration step.

```hcl
module "dns" {
  source  = "terraform-cloudflare-modules/dns/cloudflare"
  version = "~> 2.0"

  zone_name = "example.com"

  records = {
    www = {
      name    = "www"
      type    = "A"
      content = "192.0.2.10"
      proxied = false
      ttl     = 1
    }
  }
}

moved {
  from = module.dns.cloudflare_record.current
  to   = module.dns.cloudflare_dns_record.this["www"]
}
```

Select Cloudflare `= 5.28.0` in the root for the initial migration. Reinitialize to install the new module and provider.
Keep the reviewed root lockfile. The module's broader constraint permits later v5 upgrades once tested.

Use the consumer's real module path and chosen record key in each move.
For example, a former `module.records["web"]` instance needs that full indexed path in `from`.
If several old module invocations are consolidated, write a move for each old record to its new map entry.
There is no universal move inside this module because record keys are caller-selected.

A root can select only one version of a given provider. Other Cloudflare modules/resources in that root must also be compatible with v5.
Provider aliases do not allow retaining a separate v4 version.

### 4. Review and apply

The plan must not destroy or recreate existing DNS records.
Cloudflare's DNS resource supports provider-assisted state conversion during the cross-type move; the move preserves association with the existing remote record ID.

Confirm names, content, proxy status and TTL, then apply the reviewed plan.
Run a second plan to check for drift. Retain migration blocks so older workspaces can still follow the upgrade path.
If migration fails, keep the state backup and lockfile; do not apply a replacement plan or blindly downgrade a state already converted to v5.

### Input and output mapping

| v1                      | v2                                                             |
| ----------------------- | -------------------------------------------------------------- |
| `domain`                | `zone_name`, or replace lookup with `zone_id`                  |
| `dns_record_name`       | `records[key].name`; use `full_name` for an existing FQDN      |
| `dns_record_type`       | `records[key].type` (now required)                             |
| `dns_record_value`      | `records[key].content`                                         |
| `use_cf_proxy`          | `records[key].proxied`                                         |
| `comment`               | `records[key].comment`, or `defaults.comment`                  |
| `hostname` output       | `records[key].name` when using lookup mode or an explicit FQDN |
| `proxiable` output      | `records[key].proxied` to preserve its old behavior            |
| Actual proxy capability | `records[key].proxiable`                                       |

The old `proxiable` output returned whether proxying was enabled. Set `type = "A"` explicitly if you used the v1 default.

### Provider properties outside the old wrapper

Callers migrating direct resources should also review these changes:

- `data` is an object assignment, not a block. Former `data.name` and `data.proto` require reconstructing the DNS owner name, particularly for SRV.
- Top-level `value`, `allow_overwrite`, and per-record `timeouts` are absent from the v5 resource.
- `data.content` is absent; use a supported structured representation or `content`, with only one selected.
- `SPF` is not a supported v5 record type. Review any legacy SPF-type record explicitly; its type change can require replacement.
- `metadata` becomes the JSON-string `meta`; `hostname` is no longer a resource attribute.

## Taking over existing resources

v2.0 introduced optional zone management and list content. v2.1 added DNSSEC, zone settings, load
balancing and the [five public submodules](../README.md#standalone-submodules). The submodules share
the repository's release tags. Adding a call preserves existing root resource addresses. Check each
submodule's README for its state moves and give each shared resource one owner.

### Adopt existing records

For adoption of records not already in this Terraform state, import their actual IDs:

```shell
terraform import 'module.dns.cloudflare_dns_record.this["www"]' '<zone_id>/<record_id>'
```

Do not create a second managed resource for a record already tracked in state.

### Adopt an existing zone

Zone management is optional and defaults off. Existing record-only consumers keep
all resource addresses and lookup behavior. For a zone already on Cloudflare,
set `create_zone = true`, `zone_name`, and `account_id`, and remove `zone_id` or
`zone_filter`. Match the current zone properties in `zone` before importing.

Import a zone that is not already owned by another Terraform resource using a
consumer-root import block:

```hcl
import {
  to = module.dns.cloudflare_zone.this[0]
  id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

Alternatively, after configuring the module, run:

```shell
terraform import 'module.dns.cloudflare_zone.this[0]' '<zone_id>'
```

If the zone is already managed at another address in the same state, move it
instead of importing it a second time:

```hcl
moved {
  from = cloudflare_zone.existing
  to   = module.dns.cloudflare_zone.this[0]
}
```

Remove the previous resource declaration when moving it. For ownership in a
separate state, coordinate the state handoff before adopting the zone here.
Review the plan: adoption must not create, replace or delete the existing zone.
Confirm the record names and IDs remain unchanged. Switching from direct-ID
mode to a managed zone qualifies relative names, so review any resulting name diff.

Setting `create_zone = false` after adoption schedules deletion of the zone;
setting `create = false` schedules deletion of both the zone and managed records.
Zone deletion affects the entire remote zone, including records not in this module.
To return to record-only management, explicitly move or remove the zone from
Terraform ownership without destroying it, then change the module configuration.
Registrar nameserver delegation and DNSSEC DS publication are separate operations.

### Convert scalar content to a list

Existing scalar and structured entries retain their resource addresses. List entries
use `key[0]`, `key[1]`, etc. even when there is only one value. To convert an existing
scalar entry named `mail` to a list, retain its content as the first list value and
add a consumer-root move:

```hcl
moved {
  from = module.dns.cloudflare_dns_record.this["mail"]
  to   = module.dns.cloudflare_dns_record.this["mail[0]"]
}
```

For MX values, include each value's priority prefix, or keep a shared `priority`
with bare hostnames. Moving from several separately keyed entries to one list
requires one move for each previous address to its chosen new index. Review the
plan to confirm existing record IDs are retained and only additional values are
created. Moving back to scalar content needs the reverse address move.

Append to preserve existing addresses. Use [separately keyed records](../README.md#multiple-content-values)
if identity should be independent of position.

### Adopt existing DNSSEC

DNSSEC defaults to unmanaged, preserving existing consumers' record and zone addresses.
Set `create_dnssec = true` and match the intended configuration in `dnssec`.
Use `status = "active"` for signing or `status = "disabled"` to manage a disabled configuration.
Review the current signing mode before choosing multi-signer, pre-signed, or NSEC3 settings.

For DNSSEC not already owned by another resource, import using the zone ID:

```hcl
import {
  to = module.dns.cloudflare_zone_dnssec.this[0]
  id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

If another resource in the same state already owns DNSSEC, move it instead:

```hcl
moved {
  from = cloudflare_zone_dnssec.existing
  to   = module.dns.cloudflare_zone_dnssec.this[0]
}
```

Remove the previous declaration when moving ownership. Coordinate handoff when moving
between separate states. Adoption should not replace DNSSEC, the zone, or existing records;
review status and signing-flag changes carefully. Compare `dnssec_ds` with the published parent DS.
The module manages Cloudflare's DNSSEC configuration; registrar and parent-zone changes are separate.

Setting `create_dnssec = false` removes the resource and invokes provider deletion.
Setting `dnssec.status = "disabled"` keeps the resource under management.
Coordinate parent DS removal and allow it to propagate before deleting signing configuration,
as described in [Cloudflare's DNSSEC states documentation](https://developers.cloudflare.com/dns/dnssec/dnssec-states/).
To relinquish ownership while retaining remote DNSSEC, move or remove the resource from state
without destroying it before removing the module's DNSSEC configuration.

### Adopt zone DNS settings

Zone DNS settings default to unmanaged. Set `create_dns_settings = true` and supply
the desired properties in `dns_settings`; the resource targets the module's selected zone.
Record keys and addresses remain unchanged, and managing these settings does not require
`create_zone` or `create_dnssec`.

Read the zone's current DNS settings before the first apply and review the configured
changes as zone-wide writes. These are not defaults limited to records in this module.
Only set properties you intend to manage, including nested SOA and nameserver properties.
Set `nameservers.type` to `cloudflare.advanced` for Advanced Nameservers.

If a resource in the same state already manages the settings, move it rather than
allowing two resources to write the same configuration:

```hcl
moved {
  from = cloudflare_zone_dns_settings.existing
  to   = module.dns.cloudflare_zone_dns_settings.this[0]
}
```

Remove the old declaration and review the plan for unintended settings changes.
For ownership in separate states, coordinate the state handoff before applying.
Import support depends on the provider version; do not reuse the zone or DNSSEC import
commands for this resource without checking its version-specific documentation.

Setting `create_dns_settings = false` removes the settings resource from the configuration.
Do not assume that removal or null inputs restore the values that preceded Terraform ownership.
Apply any desired replacement settings explicitly before relinquishing ownership.
The existing zone and record resources retain their own ownership controls.

When supplying `dns_settings.nameservers`, its `type` is required by the provider schema.

### Adopt load balancing

All three resource maps default to empty. Existing zone and record addresses stay
unchanged. Adding an entry opts into ownership; deleting an entry or setting
`create = false` plans destruction. `enabled = false` on a balancer or pool retains
ownership and changes its enabled state instead. Monitors have no enabled flag.

Load balancers belong to the selected zone; pools and monitors belong to an account.
The module's `account_id` also supplies pools and monitors, including with a
direct zone ID or a `zone_filter`. An entry's `account_id` takes precedence over
this default. The lookup's `zone_filter.account` remains independent.
Use account and zone IDs from the same intended deployment; the module does not
perform additional account lookups to establish ownership of external IDs.

For existing resources in the same state, retain their IDs with caller-root moves:

```hcl
moved {
  from = cloudflare_load_balancer_monitor.health
  to   = module.dns.cloudflare_load_balancer_monitor.this["https"]
}

moved {
  from = cloudflare_load_balancer_pool.europe
  to   = module.dns.cloudflare_load_balancer_pool.this["europe"]
}

moved {
  from = cloudflare_load_balancer.api
  to   = module.dns.cloudflare_load_balancer.this["api"]
}
```

Remove the old declarations, copy all intended settings into the corresponding
maps, and check that the plan preserves IDs. To retain an existing proxied balancer,
explicitly set `proxied = true`: the module's default is DNS-only. Use `full_name`
for an existing hostname to prevent adding a zone suffix twice. Pool and monitor
references can use managed map keys or external IDs, including nested rule overrides.

A DNS record and a load balancer are distinct resources. Do not move a
`cloudflare_dns_record` into a load balancer address. Cloudflare creates the load
balancer's DNS entry itself; review existing records at that hostname and their
fallback behavior before enabling or disabling balancing.

Pools and monitors can serve multiple zones. Keep one owner for each shared
resource and pass output IDs to other module instances. When ownership moves
between states, coordinate the handoff before applying. For unmanaged remote
resources, use the import procedure documented for the installed provider version
and the resource type; zone-scoped and account-scoped import identifiers differ.

Check the [load balancer omissions](ARCHITECTURE.md#left-out) before adopting an existing configuration.
