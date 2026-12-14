# Pulumi Proxmox VE Provider

[![License](https://img.shields.io/github/license/muhlba91/pulumi-proxmoxve?style=for-the-badge)](LICENSE)
[![Verify workflow status](https://img.shields.io/github/actions/workflow/status/muhlba91/pulumi-proxmoxve/verify.yml?style=for-the-badge)](https://github.com/muhlba91/pulumi-proxmoxve/actions/workflows/verify.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/muhlba91/pulumi-proxmoxve/badge?style=for-the-badge)](https://scorecard.dev/viewer/?uri=github.com/muhlba91/pulumi-proxmoxve)
[![Release date](https://img.shields.io/github/release-date/muhlba91/pulumi-proxmoxve?style=for-the-badge)](https://github.com/muhlba91/pulumi-proxmoxve/releases)
[![PyPI version](https://img.shields.io/pypi/v/pulumi-proxmoxve?style=for-the-badge)](https://pypi.org/project/pulumi-proxmoxve/)
[![PyPI downloads](https://img.shields.io/pypi/dm/pulumi-proxmoxve?style=for-the-badge)](https://pypi.org/project/pulumi-proxmoxve/)
[![NuGet version](https://img.shields.io/nuget/v/Pulumi.ProxmoxVE?style=for-the-badge)](https://www.nuget.org/packages/Pulumi.ProxmoxVE/)
[![NuGet downloads](https://img.shields.io/nuget/dt/Pulumi.ProxmoxVE?style=for-the-badge)](https://www.nuget.org/packages/Pulumi.ProxmoxVE/)
[![npm version](https://img.shields.io/npm/v/@muhlba91/pulumi-proxmoxve?style=for-the-badge)](https://www.npmjs.com/package/@muhlba91/pulumi-proxmoxve)
[![npm downloads](https://img.shields.io/npm/dm/@muhlba91/pulumi-proxmoxve?style=for-the-badge)](https://www.npmjs.com/package/@muhlba91/pulumi-proxmoxve)
[![Maven Central version](https://img.shields.io/maven-central/v/io.muehlbachler.pulumi/proxmoxve?style=for-the-badge)](https://central.sonatype.com/artifact/io.muehlbachler.pulumi/proxmoxve)
[![All contributors](https://img.shields.io/github/all-contributors/muhlba91/pulumi-proxmoxve?color=ee8449&style=for-the-badge)](#contributors)
<a href="https://www.buymeacoffee.com/muhlba91" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/default-orange.png" alt="Buy Me A Coffee" height="28" width="150"></a>

A [Pulumi](https://www.pulumi.com) package to manage [Proxmox Virtual Environment](https://www.proxmox.com/en/proxmox-ve) (Proxmox VE) resources, built on the [Terraform Proxmox Provider](https://github.com/bpg/terraform-provider-proxmox).

## Installation

### Node.js (JavaScript/TypeScript)

```bash
npm install @muhlba91/pulumi-proxmoxve
# or
yarn add @muhlba91/pulumi-proxmoxve
```

### Python

```bash
pip install pulumi-proxmoxve
```

### Go

```bash
go get github.com/muhlba91/pulumi-proxmoxve/sdk/v8/go/proxmoxve
```

### .NET

```bash
dotnet add package Pulumi.ProxmoxVE
```

### Java

Maven (`pom.xml`):

```xml
<dependency>
    <groupId>io.muehlbachler.pulumi</groupId>
    <artifactId>proxmoxve</artifactId>
    <version>VERSION</version>
</dependency>
```

Gradle (`build.gradle`):

```groovy
implementation("io.muehlbachler.pulumi:proxmoxve:VERSION")
```

## Configuration

Pass Proxmox VE API credentials to the provider constructor (either an API token or username and password). Environment variables can supply these values:

- `PROXMOX_VE_ENDPOINT`: the Proxmox VE API endpoint (e.g. `https://pve.example.com:8006`)
- `PROXMOX_VE_API_TOKEN`: the Proxmox VE API token (alternative to username and password)
- `PROXMOX_VE_USERNAME`: the Proxmox VE username
- `PROXMOX_VE_PASSWORD`: the Proxmox VE password
- `PROXMOX_VE_INSECURE`: set to `true` to skip TLS certificate verification

## Usage

### TypeScript

```typescript
import * as proxmox from '@muhlba91/pulumi-proxmoxve';

const provider = new proxmox.Provider('proxmoxve', {
  endpoint: process.env.PROXMOX_VE_ENDPOINT,
  username: process.env.PROXMOX_VE_USERNAME,
  password: process.env.PROXMOX_VE_PASSWORD,
  insecure: process.env.PROXMOX_VE_INSECURE === 'true',
});

const vm = new proxmox.VmLegacy('my-vm', {
  nodeName: 'pve-node-1',
}, { provider });
```

## Migration

### Migration from v7 to v8

Version 8 aligns resource names with the upstream Terraform provider's transition to the Terraform Plugin Framework.

- Standardized Resource Names: Custom resource name and ID overrides are deprecated in favor of the upstream `proxmox_` prefix.
- Legacy Namespacing: Resources that previously started with `proxmox_virtual_environment_` moved to a `Legacy` naming format (e.g. `proxmoxve:VM/virtualMachine:VirtualMachine` is now `proxmoxve:index/vmLegacy:VmLegacy`).
- Standardized Resource IDs: Resources with an `id` input exposed by the Terraform provider (primarily Plugin Framework resources) use `resourceId` instead.

#### State Migration

Export the stack state, update the resource tokens and re-import:

```bash
# export current state
pulumi stack export > stack.json
# replace legacy VM token
sed -i 's/proxmoxve:VM\/virtualMachine:VirtualMachine/proxmoxve:index\/vmLegacy:VmLegacy/g' stack.json
# import updated state
pulumi stack import < stack.json
```

#### ID Migration

Update resources that exposed a resource-specific ID input to use `resourceId`:

```typescript
// before
const vnet = new proxmox.sdn.Vnet('my-vnet', {
  vnetId: '1',
});

// after
const vnet = new proxmox.sdn.Vnet('my-vnet', {
  resourceId: '1',
});
```

## Development

Tool versions (Go, golangci-lint, actionlint, rumdl, Pulumi, pulumictl, GoReleaser, Node, Yarn, Python, .NET, Java, fnox, Vault) are managed with [mise](https://mise.jdx.dev): run `mise trust` and `mise install` once, then use `make build`, `make lint_provider` or `make test`.

### Secrets

Release credentials (Java signing key and Sonatype publishing login) are read from Vault through [fnox](https://fnox.jdx.dev) as configured in `fnox.toml`.

- CI: `hashicorp/vault-action` logs in via GitHub OIDC (`exportToken`); fnox reads the values listed in `fnox.toml`.
- Locally: Set `VAULT_ADDR`, log in with the Vault CLI and run commands via `fnox exec -- <command>`. `fnox.local.toml` (gitignored) overrides values.

## Reference

- [Terraform Proxmox Provider Documentation](https://registry.terraform.io/providers/bpg/proxmox/latest/docs)
- [Proxmox VE API Viewer](https://pve.proxmox.com/pve-docs/api-viewer/index.html)
- [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)

## Contributors

Thanks goes to these wonderful people ([emoji key](https://allcontributors.org/docs/en/emoji-key)):

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://muehlbachler.io/"><img src="https://avatars.githubusercontent.com/u/653739?v=4?s=100" width="100px;" alt="Daniel Mühlbachler-Pietrzykowski"/><br /><sub><b>Daniel Mühlbachler-Pietrzykowski</b></sub></a><br /><a href="#maintenance-muhlba91" title="Maintenance">🚧</a> <a href="https://github.com/muhlba91/pulumi-proxmoxve/commits?author=muhlba91" title="Code">💻</a> <a href="https://github.com/muhlba91/pulumi-proxmoxve/commits?author=muhlba91" title="Documentation">📖</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/NCMartins"><img src="https://avatars.githubusercontent.com/u/11583533?v=4?s=100" width="100px;" alt="Nelson Costa Martins"/><br /><sub><b>Nelson Costa Martins</b></sub></a><br /><a href="#example-NCMartins" title="Examples">💡</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/guineveresaenger"><img src="https://avatars.githubusercontent.com/u/13116240?v=4?s=100" width="100px;" alt="Guinevere Saenger"/><br /><sub><b>Guinevere Saenger</b></sub></a><br /><a href="https://github.com/muhlba91/pulumi-proxmoxve/commits?author=guineveresaenger" title="Documentation">📖</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/susanev"><img src="https://avatars.githubusercontent.com/u/5489125?v=4?s=100" width="100px;" alt="Susan Evans"/><br /><sub><b>Susan Evans</b></sub></a><br /><a href="https://github.com/muhlba91/pulumi-proxmoxve/commits?author=susanev" title="Documentation">📖</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/zamrih"><img src="https://avatars.githubusercontent.com/u/1061718?v=4?s=100" width="100px;" alt="zamrih"/><br /><sub><b>zamrih</b></sub></a><br /><a href="https://github.com/muhlba91/pulumi-proxmoxve/commits?author=zamrih" title="Code">💻</a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind welcome!
