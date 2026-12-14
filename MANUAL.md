# SHIELD Genesis Kit Manual

The **SHIELD Genesis Kit** deploys the SHIELD Cloud Data Protection suite, allowing you to back up your sensitive cloud infrastructure and application data.

## Version Compatibility

| Component | Version Required |
|-----------|-----------------|
| Genesis | v2.7.6+ |
| BOSH | v270.x+ |
| Stemcell | Ubuntu Jammy |

## Base Parameters

- `shield_static_ip` - The static IP address of the SHIELD core. This must be designated as static in the chosen network's cloud config definition.

- `external_domain` - Optional; the DNS name set up for the shield server. This is used for certificate validation if present.

- `installation` - The name of the SHIELD installation, as reported from inside the SHIELD UI. Defaults to `S.H.I.E.L.D.`

## HTTP(S) Proxy Parameters

- `http_proxy` - (Optional) URL of an HTTP proxy to use for any outbound HTTP (non-TLS) communication.

- `https_proxy` - (Optional) URL of an HTTP proxy to use for any outbound HTTPS (TLS) communication.

- `no_proxy` - A list of IPs, FQDNs, partial domains, etc. to skip the proxy and connect to directly. This has no effect if the `http_proxy` and `https_proxy` are not set.

  This is currently encoded as a comma-separated string, **not** a YAML list.

## Sizing and Deployment Parameters

- `shield_disk_pool` - The persistent disk pool that SHIELD VMs will use. This pool must exist in your cloud config. Defaults to `shield`.

- `shield_vm_type` - What type of VM to deploy. This type must exist in your cloud config. Defaults to `small`.

- `shield_network` - What network to deploy SHIELD into. This network must be defined in your cloud config. Defaults to `shield`.

- `stemcell_os` - The operating system you want to deploy SHIELD on. This defaults to `ubuntu-noble`.

- `stemcell_version` - The version of the stemcell to deploy. Defaults to `latest`, which is usually what you want.

- `availability_zone` - What BOSH availability zone to deploy SHIELD into. The chosen network must have at least one subnet in this zone, and the zone itself must be defined in your cloud config. Defaults to `z1`.

  **Note**: This Genesis Kit only deploys a single-instance SHIELD so availability zone configuration will not bring high availability to the deployment.

## Certificate Parameters

- `ca_validity_period` - The validity period for the CA certificate in days. Defaults to 10 years (3650 days).

- `cert_validity_period` - The validity period for the server certificate in days. Defaults to 1 year (365 days).

## Available Features

- `oauth` - Enables OAuth2 SHIELD authentication to a backend like Github, UAA, or Okta. See the _Examples_ section for more details on properly configuring authentication providers.

- `secure` - Configure the admin user account. By default, the admin user account credentials are static. Use this feature to have a password generated automatically and optionally specify an alternative username by setting `params.admin_username` in the environment file. The password can then be rotated as needed by your company's security policy.

- `postgres-addon` - Uses PostgreSQL for database storage instead of the default SQLite database. Requires the `postgres-addon-version` parameter to specify which PostgreSQL version to use (9.0, 9.1, 9.2, 9.3, 9.4, 9.5, 9.6, 10, 11).

- `okta` - Enables Okta authentication integration. Requires credentials to be stored in the vault.

- `webdav-store` - Runs the SHIELD release `store` job on the SHIELD VM and generates its password, so that we have a WebDAV backup store without anything external. See [WebDAV Backup Store](#webdav-backup-store).

- `resolute` - **Experimental.** Deploys on the ubuntu-resolute stemcell instead of ubuntu-noble. See [Ubuntu Resolute Stemcells](#ubuntu-resolute-stemcells).

## Cloud Provider Support

This kit has been tested with the following IaaS providers:

- AWS
- vSphere
- GCP
- STACKIT (with full OpenStack parity)

## Cloud Configuration

By default, SHIELD uses the following VM types/networks/disk pools from your Cloud Config. Feel free to override them in your environment, if you would rather they used entities already existing in your Cloud Foundry:

```yaml
params:
  shield_network:   shield
  shield_disk_pool: shield # should be at least 1GB
  shield_vm_type:   small # VMs should have at least 1 CPU, and 1GB of memory
```

## WebDAV Backup Store

SHIELD needs a storage backend before it can take a backup, and a fresh deployment has none. The `webdav-store` feature gives us one without leaving the deployment, by running the `store` job from the SHIELD release on the same VM as the core.

```yaml
kit:
  features:
  - webdav-store
```

The `store` job is an nginx server with WebDAV enabled. It listens on port 9080 for plain HTTP, which redirects to HTTPS, and on port 9443 for HTTPS. The core already holds ports 80, 443, 8080, and 8200, so these are the defaults. We can change them with `params.webdav_port` and `params.webdav_ssl_port`. The job serves the kit server certificate, whose names include `params.shield_static_ip`, so clients that trust the kit CA can reach the store at `https://<shield_static_ip>:9443` without an exception.

Access to the store requires a user name and password. The user name is `shield` unless we set `params.webdav_username`. The kit generates a 32 character password and keeps it in the environment's vault at `webdav:password`, next to the other SHIELD secrets, so `genesis add-secrets` creates it and an existing value is never rotated by a deploy. We can read it back with `safe get` when we register the store.

The store job only starts on current nginx from SHIELD 9.4.2 onward, so the feature pins that release. An environment that turns on the `resolute` feature already uses the same release, and the two pins agree.

The feature deploys the store, and it does not register the store with SHIELD. Once the core is initialized and unlocked, we create a tenant store of type `webdav` that points at `https://<shield_static_ip>:9443`, with the user name above and the generated password. We can do that in the web UI, or we can write the store as a JSON file with mode 600 and send it with `shield curl`, so that the password never appears in a command line. A store is healthy once `shield test-store` completes, and any backup job we create afterward can use it.

Archives are written under `/var/vcap/store/webdav` on the persistent disk of the SHIELD VM. Purging an archive in SHIELD removes its record, but it may leave the file in place, so we check that directory when we reclaim space.

## Ubuntu Resolute Stemcells

The kit deploys SHIELD on ubuntu-noble stemcells unless we ask for something else. Adding the `resolute` feature moves the shield instance group onto ubuntu-resolute.

```yaml
kit:
  features:
  - resolute

params:
  stemcell_version: "0.184"
```

The feature is experimental, so we recommend trying it on a canary SHIELD before we point anything real at it. It sets the stemcell `os` to `ubuntu-resolute`, and `stemcell_version` still selects the version, which defaults to `latest`. We pin it to a resolute version such as `"0.184"`, so that the environment stays on a known resolute build when a newer stemcell is uploaded. The feature works the same with or without `ocfp`. Because the feature owns the stemcell os, an environment that sets `params.stemcell_os` to anything else is refused. An environment that sets `params.stemcell_os` to `ubuntu-resolute` without the feature is refused as well.

Resolute ships without runit, so the `chpst` command is missing. The SHIELD release calls `chpst` in the control scripts that do not run under bpm, which means shieldd, its vault, and shield-agent cannot start on resolute. Every release up to and including 9.4.0, which is the version this kit pins by default, has the problem.

For that reason the feature pins SHIELD 9.4.2. The 9.4.1 release was the first to replace `chpst` with `setpriv`, and 9.4.2 also lets the optional `store` job start on current nginx. The feature uses that release in place of the pinned one for the environments that turn the feature on. Noble deployments keep the pinned release, and the environment file needs no extra parameters.

The shield-agent job comes from the same release, so the pin covers it. The `runtime-config` addon reads the SHIELD version from the last deployment, which means the agent that it installs on other deployments follows the pinned 9.4.2 release. The director must therefore have that release uploaded before we upload that runtime config.

The kit does not deploy the bpm release, so unlike other kits there is no bpm pin to add. Before the first deploy we need to do two things on the director:

- Upload the resolute stemcell to the director that deploys SHIELD, since both the compilation VMs and the instances need it.

- Make sure the director's runtime config carries bosh-dns 1.39.31 or later. Earlier bosh-dns releases do not run on resolute.

## Available Addons

- `visit` - Open up the SHIELD Web UI in your browser (only works on macOS, currently).

- `runtime-config` - Generate a good starting point configuration for deploying the SHIELD agent via BOSH as an addon.

  The addon prints the runtime config and then asks whether to upload it. Pass `--yes`, or its short form `-y`, to upload without being asked. Setting `BOSH_NON_INTERACTIVE` does the same thing. Use one of them whenever the addon runs in a pipeline, because a prompt written there is invisible and nobody can answer it. Pass `--no-upload` when we only want to read the config. Pass `--vaultify` to keep the CA certificate and the agent key as vault operators rather than literal values.

  By default the addon keeps the agent off every VM that already runs the `shield-agent` job. Set `params.agent_excluded_deployments` to a list of deployment names to keep the agent off those deployments instead, such as a deployment whose VMs refuse jobs they don't declare. The addon then excludes SHIELD's own deployment and each listed deployment by name. BOSH reads every rule of one exclude together, so the list replaces the job rule rather than adding to it. That means we also list any other deployment that runs `shield-agent` itself. Each entry is a deployment's full name, with no glob characters.

  ```yaml
  params:
    agent_excluded_deployments:
      - lab-mgmt-hosted
  ```

## Examples

### Basic Deployment with Custom Cloud Config Types

```yaml
---
kit:
  name:    shield
  version: 1.9.0

genesis:
  env: acme-us-east-1-prod

params:
  shield_static_ip: 10.0.0.7
  shield_network:   core-infra
  shield_disk_pool: backups
  shield_vm_type:   std.small.1c.2gb
```

### Enabling PostgreSQL Addon

```yaml
---
kit:
  name:    shield
  version: 1.9.0
  features:
    - postgres-addon

genesis:
  env: acme-us-east-1-prod

params:
  shield_static_ip: 10.0.0.7
  postgres-addon-version: 11
```

### Enabling Secure Admin Credentials

```yaml
---
kit:
  name:    shield
  version: 1.9.0
  features:
    - secure

genesis:
  env: acme-us-east-1-prod

params:
  shield_static_ip: 10.0.0.7
  admin_username: shield-admin  # Optional, defaults to 'admin'
```

### Enabling Github as an OAuth2 Authentication Provider

```yaml
---
kit:
  name:    shield
  version: 1.9.0
  features:
    - oauth

genesis:
  env: acme-us-east-1-dev

params:
  shield_static_ip: 10.0.0.7
  authentication:
    - name:       Github
      identifier: github
      backend:    github
      properties:
        client_id:     <client-id>
        client_secret: <client-secret>
        mapping:
          - github: starkandwayne  # <-- github org name
            tenant: starkandwayne  # <-- shield tenant name
            rights:
              - team: Owners       # <-- github team name
                role: admin        # <-- shield role name
              - team: Engineering  #   (first match wins)
                role: engineer
              - role: operator     # = (default match)
          - github: starkandwayne
            tenant: SYSTEM
            rights:
              - team: Owners
                role: admin
```

### Enabling Cloud Foundry UAA as an OAuth2 Authentication Provider

```yaml
---
kit:
  name:    shield
  version: 1.9.0
  features:
    - oauth

genesis:
  env: acme-us-east-1-dev

params:
  shield_static_ip: 10.0.0.7
  authentication:
    - name:       UAA
      identifier: uaa1
      backend:    uaa
      properties:
        client_id:       <client-id>
        client_secret:   <client-secret>
        uaa_endpoint:    https://uaa.shield.10.10.10.10.netip.cc:8443
        skip_verify_tls: true
        mapping:
          - tenant: UAA          # <-- shield tenant name
            rights:
              - scim: uaa.admin  # <-- uaa scim right
                role: admin      # <-- shield role
                                #   (first match wins)
              - scim: cloud_controller.write
                role: engineer
              - role: operator   # = (default match)
          - tenant: UAA Admins
            rights:
              - scim: uaa.admin
                role: admin
```

### Enabling Okta as an Authentication Provider

```yaml
---
kit:
  name:    shield
  version: 1.9.0
  features:
    - oauth
    - okta

genesis:
  env: acme-us-east-1-dev

params:
  shield_static_ip: 10.0.0.7
```

Note: The Okta configuration requires the following credentials to be stored in your vault:

```
$ genesis do my-shield-env -- vault put secret/path/to/okta client_id=... client_secret=... domain=... auth_server=...
```

## STACKIT Support

SHIELD Genesis Kit now supports the STACKIT IaaS provider with full OpenStack parity. This allows you to deploy SHIELD on STACKIT cloud infrastructure. Configure your cloud-config to use STACKIT networks, VM types, and disk pools.

Example STACKIT configuration:

```yaml
---
kit:
  name:    shield
  version: 1.9.0

genesis:
  env: stackit-eu-prod

params:
  shield_static_ip: 10.10.10.5
  shield_network:   stackit-network
  shield_disk_pool: stackit-disk
  shield_vm_type:   stackit-vm
```

## Troubleshooting

### Common Issues

1. **Connection Refused**: Ensure that security groups/firewall rules allow traffic to your SHIELD API endpoint.

2. **Authentication Issues**: Check that your OAuth provider is correctly configured and the appropriate mappings are in place.

3. **Disk Space Problems**: If backups are failing, check disk space with `bosh ssh shield/0 -c "df -h"`.

4. **Certificate Validation Errors**: Ensure your `external_domain` matches the domain being used to access SHIELD.

### Recovering Admin Password

If you need to recover the admin password for a deployment that uses the `secure` feature:

```
$ genesis do my-shield-env -- vault get secret/path/to/failsafe:admin_password
```

## Caveats

SHIELD requires mutual visibility with the hosts where its agents execute. It is currently impossible for a SHIELD core to properly orchestrate a SHIELD Agent that exists behind a NAT gateway, in another sequestered network.

## History

- Version 1.9.0: Added STACKIT IaaS provider support with OpenStack parity.
- Version 1.8.0: Refactored hooks to Perl modules. Extracted addons to their own hook scripts.
- Version 1.7.0: Updated to use Ubuntu Jammy stemcells.
- Version 0.3.0: First version to support Genesis 2.6 hooks for addon scripts and `genesis info`.