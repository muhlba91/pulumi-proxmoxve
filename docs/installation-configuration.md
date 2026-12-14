---
title: Proxmox Virtual Environment (Proxmox VE) Installation & Configuration
meta_desc: Install and configure the Proxmox VE Provider for Pulumi.
layout: package
---

## Installation

The Proxmox Virtual Environment (Proxmox VE) provider is available in all Pulumi languages:

- JavaScript/TypeScript: [`@muhlba91/pulumi-proxmoxve`](https://www.npmjs.com/package/@muhlba91/pulumi-proxmoxve)
- Python: [`pulumi-proxmoxve`](https://pypi.org/project/pulumi-proxmoxve/)
- Go: [`github.com/muhlba91/pulumi-proxmoxve/sdk/v8/go/proxmoxve`](https://pkg.go.dev/github.com/muhlba91/pulumi-proxmoxve/sdk/v8/go/proxmoxve)
- .NET: [`Pulumi.ProxmoxVE`](https://www.nuget.org/packages/Pulumi.ProxmoxVE)
- Java: [`io.muehlbachler.pulumi:proxmoxve`](https://central.sonatype.com/artifact/io.muehlbachler.pulumi/proxmoxve)

## Configuring Credentials

Pulumi authenticates directly against the Proxmox VE API from the local machine; credentials are never sent to pulumi.com.

Because the upstream Terraform provider uses nested configuration blocks, pass credentials explicitly to a `Provider` instance:

1. Export the environment variables (use either `PROXMOX_VE_API_TOKEN` or `PROXMOX_VE_USERNAME` and `PROXMOX_VE_PASSWORD`):

   ```bash
   export PROXMOX_VE_ENDPOINT="https://pve.example.com:8006"
   export PROXMOX_VE_USERNAME="root@pam"
   export PROXMOX_VE_PASSWORD="PASSWORD"
   export PROXMOX_VE_INSECURE="false"
   ```

1. Instantiate the provider (TypeScript example):

   ```typescript
   import * as proxmox from '@muhlba91/pulumi-proxmoxve';

   const provider = new proxmox.Provider('proxmoxve', {
     endpoint: process.env.PROXMOX_VE_ENDPOINT,
     username: process.env.PROXMOX_VE_USERNAME,
     password: process.env.PROXMOX_VE_PASSWORD,
     insecure: process.env.PROXMOX_VE_INSECURE === 'true',
   });
   ```

1. Pass `provider` in the resource options:

   ```typescript
   const server = new proxmox.VmLegacy('vm', {
     nodeName: 'pve1',
   }, { provider });
   ```
