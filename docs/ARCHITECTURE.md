# `terraform-cloudflare-dns` Architecture

One call manages DNS for one zone. It can own the zone or use an existing one. Caller-supplied keys
identify records, load balancers, pools and monitors. A list of record values adds a position to the key,
so `mail[0]` and `mail[1]` are separate Terraform resources with separate Cloudflare IDs.

## Coverage

This section describes what each module owns, and the generated [root report](SCHEMA.md) and
submodule reports linked in the table list the provider fields.

### Managed resources

| Resource                                        | Where                       | Purpose                                                               |
| ----------------------------------------------- | --------------------------- | --------------------------------------------------------------------- |
| `cloudflare_zone`                               | Root                        | Create the zone when the caller opts in.                              |
| `cloudflare_zone_dns_settings`                  | Root                        | Manage DNS behavior across the zone.                                  |
| `cloudflare_zone_dnssec`                        | Root                        | Configure signing independently of zone creation.                     |
| `cloudflare_dns_record`                         | Root                        | Manage one record for each scalar, structured record or list element. |
| `cloudflare_load_balancer`                      | Root                        | Direct traffic for a hostname to pools.                               |
| `cloudflare_load_balancer_pool`                 | Root                        | Group origins in an account for steering and failover.                |
| `cloudflare_load_balancer_monitor`              | Root                        | Check origin health for one or more pools.                            |
| `cloudflare_account_dns_settings`               | [Account settings][account] | Enforce DNS-only behavior and set defaults for new zones.             |
| `cloudflare_dns_firewall`                       | [DNS Firewall][firewall]    | Protect external authoritative nameservers with a firewall cluster.   |
| `cloudflare_account_dns_settings_internal_view` | [Internal views][views]     | Group internal zones into views.                                      |
| `cloudflare_load_balancer_monitor_group`        | [Monitor groups][groups]    | Combine existing health monitors for use by pools.                    |
| `cloudflare_dns_zone_transfers_acl`             | [Zone transfers][transfers] | Control access to transfers at the account level.                     |
| `cloudflare_dns_zone_transfers_tsig`            | [Zone transfers][transfers] | Manage signing keys for transfer peers.                               |
| `cloudflare_dns_zone_transfers_peer`            | [Zone transfers][transfers] | Define a reusable transfer peer.                                      |
| `cloudflare_dns_zone_transfers_incoming`        | [Zone transfers][transfers] | Receive a zone from primary nameservers.                              |
| `cloudflare_dns_zone_transfers_outgoing`        | [Zone transfers][transfers] | Send a zone to secondary nameservers.                                 |

### Left out

- The zone data source has no separate ID selector here. A direct `zone_id` bypasses lookup. Names and filters use the data source.
- Custom nameserver sets must already exist. The provider can select a set for a zone but has no dedicated resource to create one.
- The account defaults cannot select a nameserver set. The provider exposes that choice only in the zone's DNS settings.
- The load balancer's `pool_sets` block is absent from the typed interface. The module supports direct pool references and steering rules.
  Pool sets are [planned work](TODO.md).
- Registrar delegation and publication of DNSSEC DS records happen in the parent zone. The registrar or parent-zone operator controls them.
- Gateway policies, resolver selection and client connectivity belong to Zero Trust. An internal view defines zone membership only.
- Workers have a separate deployment lifecycle in `terraform-cloudflare-workers`. DNS records cannot deploy Worker code.

## Zone and record ownership

The caller chooses separately whether to manage the zone, DNSSEC and zone settings. When enabled here, DNSSEC and settings
precede both records and load balancers. Cloudflare creates the DNS entry for a load balancer.
The internal `record-inputs` helper converts normalized records to their declared types and owns no resources.

## Shared resources

Call the public submodules independently. Each account needs only one owner for its DNS defaults.
Clusters, views, groups and transfer resources use caller-supplied map keys. Pass resource IDs between calls
so that several zones can share a resource without claiming it twice.

Terraform creates referenced monitors before pools and pools before load balancers. A group can combine
monitors from several calls. Internal views take zone IDs, so zones can join several views.

The zone transfer module can serve several zones. Peers can reference managed TSIG keys. Transfers wait for the access lists and can
reference managed peers or external peer IDs.

<!-- INTERNAL REFERENCES -->

<!-- File references -->

[account]: ../modules/account-settings/docs/SCHEMA.md
[firewall]: ../modules/dns-firewall/docs/SCHEMA.md
[views]: ../modules/internal-views/docs/SCHEMA.md
[groups]: ../modules/monitor-groups/docs/SCHEMA.md
[transfers]: ../modules/zone-transfers/docs/SCHEMA.md
