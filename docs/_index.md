---
title: Proxmox Virtual Environment (Proxmox VE)
meta_desc: Provides an overview of the Proxmox VE Provider for Pulumi.
layout: package
---

The [Proxmox Virtual Environment](https://www.proxmox.com/en/proxmox-ve) (Proxmox VE) provider for Pulumi provisions virtual machines, containers and cluster resources.

## Example

{{< chooser language "javascript,typescript,python,go,csharp,java" >}}

{{% choosable language javascript %}}

```javascript
const proxmox = require('@muhlba91/pulumi-proxmoxve');

const virtualMachine = new proxmox.VmLegacy('vm', {
    nodeName: 'pve1',
    agent: {
        enabled: false,
        trim: true,
        type: 'virtio',
    },
    bios: 'seabios',
    cpu: {
        cores: 1,
        sockets: 1,
    },
    clone: {
        nodeName: 'pve1',
        vmId: 9000,
        full: true,
    },
    disks: [
        {
            interface: 'scsi0',
            datastoreId: 'local-lvm',
            size: 32,
            fileFormat: 'qcow2',
        },
    ],
    memory: {
        dedicated: 1024,
    },
    name: 'proxmox-vm',
    networkDevices: [
        {
            bridge: 'vmbr0',
            model: 'virtio',
        },
    ],
    onBoot: true,
    operatingSystem: {
        type: 'l26',
    },
    initialization: {
        type: 'nocloud',
        datastoreId: 'local-lvm',
        dns: {
            domain: 'example.com',
            servers: ['1.1.1.1', '1.0.0.1'],
        },
        ipConfigs: [
            {
                ipv4: {
                    address: '10.0.0.10/24',
                    gateway: '10.0.0.1',
                },
                ipv6: {
                    address: 'fd91:0812:a17f:6194::10/64',
                    gateway: 'fd91:0812:a17f:6194::1',
                },
            },
        ],
        userAccount: {
            username: 'proxmox',
            password: 'PASSWORD',
            keys: ['SSH_PUBLIC_KEY'],
        },
    },
});
```

{{% /choosable %}} {{% choosable language typescript %}}

```typescript
import * as proxmox from '@muhlba91/pulumi-proxmoxve';

const virtualMachine = new proxmox.VmLegacy('vm', {
    nodeName: 'pve1',
    agent: {
        enabled: false,
        trim: true,
        type: 'virtio',
    },
    bios: 'seabios',
    cpu: {
        cores: 1,
        sockets: 1,
    },
    clone: {
        nodeName: 'pve1',
        vmId: 9000,
        full: true,
    },
    disks: [
        {
            interface: 'scsi0',
            datastoreId: 'local-lvm',
            size: 32,
            fileFormat: 'qcow2',
        },
    ],
    memory: {
        dedicated: 1024,
    },
    name: 'proxmox-vm',
    networkDevices: [
        {
            bridge: 'vmbr0',
            model: 'virtio',
        },
    ],
    onBoot: true,
    operatingSystem: {
        type: 'l26',
    },
    initialization: {
        type: 'nocloud',
        datastoreId: 'local-lvm',
        dns: {
            domain: 'example.com',
            servers: ['1.1.1.1', '1.0.0.1'],
        },
        ipConfigs: [
            {
                ipv4: {
                    address: '10.0.0.10/24',
                    gateway: '10.0.0.1',
                },
                ipv6: {
                    address: 'fd91:0812:a17f:6194::10/64',
                    gateway: 'fd91:0812:a17f:6194::1',
                },
            },
        ],
        userAccount: {
            username: 'proxmox',
            password: 'PASSWORD',
            keys: ['SSH_PUBLIC_KEY'],
        },
    },
});
```

{{% /choosable %}} {{% choosable language python %}}

```python
import pulumi_proxmoxve as proxmox

virtual_machine = proxmox.VmLegacy(
    "vm",
    node_name="pve1",
    agent=proxmox.VmLegacyAgentArgs(
        enabled=False,
        trim=True,
        type="virtio",
    ),
    bios="seabios",
    cpu=proxmox.VmLegacyCpuArgs(
        cores=1,
        sockets=1,
    ),
    clone=proxmox.VmLegacyCloneArgs(
        node_name="pve1",
        vm_id=9000,
        full=True,
    ),
    disks=[
        proxmox.VmLegacyDiskArgs(
            interface="scsi0",
            datastore_id="local-lvm",
            size=32,
            file_format="qcow2",
        ),
    ],
    memory=proxmox.VmLegacyMemoryArgs(
        dedicated=1024,
    ),
    name="proxmox-vm",
    network_devices=[
        proxmox.VmLegacyNetworkDeviceArgs(
            bridge="vmbr0",
            model="virtio",
        ),
    ],
    on_boot=True,
    operating_system=proxmox.VmLegacyOperatingSystemArgs(
        type="l26",
    ),
    initialization=proxmox.VmLegacyInitializationArgs(
        type="nocloud",
        datastore_id="local-lvm",
        dns=proxmox.VmLegacyInitializationDnsArgs(
            domain="example.com",
            servers=["1.1.1.1", "1.0.0.1"],
        ),
        ip_configs=[
            proxmox.VmLegacyInitializationIpConfigArgs(
                ipv4=proxmox.VmLegacyInitializationIpConfigIpv4Args(
                    address="10.0.0.10/24",
                    gateway="10.0.0.1",
                ),
                ipv6=proxmox.VmLegacyInitializationIpConfigIpv6Args(
                    address="fd91:0812:a17f:6194::10/64",
                    gateway="fd91:0812:a17f:6194::1",
                ),
            ),
        ],
        user_account=proxmox.VmLegacyInitializationUserAccountArgs(
            username="proxmox",
            password="PASSWORD",
            keys=["SSH_PUBLIC_KEY"],
        ),
    ),
)
```

{{% /choosable %}} {{% choosable language go %}}

```go
package main

import (
	"github.com/muhlba91/pulumi-proxmoxve/sdk/v8/go/proxmoxve"
	"github.com/pulumi/pulumi/sdk/v3/go/pulumi"
)

func main() {
	pulumi.Run(func(ctx *pulumi.Context) error {
		_, err := proxmoxve.NewVmLegacy(ctx, "vm", &proxmoxve.VmLegacyArgs{
			NodeName: pulumi.String("pve1"),
			Agent: &proxmoxve.VmLegacyAgentArgs{
				Enabled: pulumi.Bool(false),
				Trim:    pulumi.Bool(true),
				Type:    pulumi.String("virtio"),
			},
			Bios: pulumi.String("seabios"),
			Cpu: &proxmoxve.VmLegacyCpuArgs{
				Cores:   pulumi.Int(1),
				Sockets: pulumi.Int(1),
			},
			Clone: &proxmoxve.VmLegacyCloneArgs{
				NodeName: pulumi.String("pve1"),
				VmId:     pulumi.Int(9000),
				Full:     pulumi.Bool(true),
			},
			Disks: proxmoxve.VmLegacyDiskArray{
				&proxmoxve.VmLegacyDiskArgs{
					Interface:   pulumi.String("scsi0"),
					DatastoreId: pulumi.String("local-lvm"),
					Size:        pulumi.Int(32),
					FileFormat:  pulumi.String("qcow2"),
				},
			},
			Memory: &proxmoxve.VmLegacyMemoryArgs{
				Dedicated: pulumi.Int(1024),
			},
			Name: pulumi.String("proxmox-vm"),
			NetworkDevices: proxmoxve.VmLegacyNetworkDeviceArray{
				&proxmoxve.VmLegacyNetworkDeviceArgs{
					Bridge: pulumi.String("vmbr0"),
					Model:  pulumi.String("virtio"),
				},
			},
			OnBoot: pulumi.Bool(true),
			OperatingSystem: &proxmoxve.VmLegacyOperatingSystemArgs{
				Type: pulumi.String("l26"),
			},
			Initialization: &proxmoxve.VmLegacyInitializationArgs{
				Type:        pulumi.String("nocloud"),
				DatastoreId: pulumi.String("local-lvm"),
				Dns: &proxmoxve.VmLegacyInitializationDnsArgs{
					Domain: pulumi.String("example.com"),
					Servers: pulumi.StringArray{
						pulumi.String("1.1.1.1"),
						pulumi.String("1.0.0.1"),
					},
				},
				IpConfigs: proxmoxve.VmLegacyInitializationIpConfigArray{
					&proxmoxve.VmLegacyInitializationIpConfigArgs{
						Ipv4: &proxmoxve.VmLegacyInitializationIpConfigIpv4Args{
							Address: pulumi.String("10.0.0.10/24"),
							Gateway: pulumi.String("10.0.0.1"),
						},
						Ipv6: &proxmoxve.VmLegacyInitializationIpConfigIpv6Args{
							Address: pulumi.String("fd91:0812:a17f:6194::10/64"),
							Gateway: pulumi.String("fd91:0812:a17f:6194::1"),
						},
					},
				},
				UserAccount: &proxmoxve.VmLegacyInitializationUserAccountArgs{
					Username: pulumi.String("proxmox"),
					Password: pulumi.String("PASSWORD"),
					Keys: pulumi.StringArray{
						pulumi.String("SSH_PUBLIC_KEY"),
					},
				},
			},
		})
		return err
	})
}
```

{{% /choosable %}} {{% choosable language csharp %}}

```csharp
using System.Threading.Tasks;
using Pulumi;
using Pulumi.ProxmoxVE;
using Pulumi.ProxmoxVE.Inputs;

class Program
{
    static Task<int> Main() =>
        Deployment.RunAsync(() =>
        {
            var virtualMachine = new VmLegacy("vm", new VmLegacyArgs
            {
                NodeName = "pve1",
                Agent = new VmLegacyAgentArgs
                {
                    Enabled = false,
                    Trim = true,
                    Type = "virtio",
                },
                Bios = "seabios",
                Cpu = new VmLegacyCpuArgs
                {
                    Cores = 1,
                    Sockets = 1,
                },
                Clone = new VmLegacyCloneArgs
                {
                    NodeName = "pve1",
                    VmId = 9000,
                    Full = true,
                },
                Disks =
                {
                    new VmLegacyDiskArgs
                    {
                        Interface = "scsi0",
                        DatastoreId = "local-lvm",
                        Size = 32,
                        FileFormat = "qcow2",
                    },
                },
                Memory = new VmLegacyMemoryArgs
                {
                    Dedicated = 1024,
                },
                Name = "proxmox-vm",
                NetworkDevices =
                {
                    new VmLegacyNetworkDeviceArgs
                    {
                        Bridge = "vmbr0",
                        Model = "virtio",
                    },
                },
                OnBoot = true,
                OperatingSystem = new VmLegacyOperatingSystemArgs
                {
                    Type = "l26",
                },
                Initialization = new VmLegacyInitializationArgs
                {
                    Type = "nocloud",
                    DatastoreId = "local-lvm",
                    Dns = new VmLegacyInitializationDnsArgs
                    {
                        Domain = "example.com",
                        Servers =
                        {
                            "1.1.1.1",
                            "1.0.0.1",
                        },
                    },
                    IpConfigs =
                    {
                        new VmLegacyInitializationIpConfigArgs
                        {
                            Ipv4 = new VmLegacyInitializationIpConfigIpv4Args
                            {
                                Address = "10.0.0.10/24",
                                Gateway = "10.0.0.1",
                            },
                            Ipv6 = new VmLegacyInitializationIpConfigIpv6Args
                            {
                                Address = "fd91:0812:a17f:6194::10/64",
                                Gateway = "fd91:0812:a17f:6194::1",
                            },
                        },
                    },
                    UserAccount = new VmLegacyInitializationUserAccountArgs
                    {
                        Username = "proxmox",
                        Password = "PASSWORD",
                        Keys =
                        {
                            "SSH_PUBLIC_KEY",
                        },
                    },
                },
            });
        });
}
```

{{% /choosable %}} {{% choosable language java %}}

```java
package myproject;

import com.pulumi.Context;
import com.pulumi.Pulumi;
import io.muehlbachler.pulumi.proxmoxve.VmLegacy;
import io.muehlbachler.pulumi.proxmoxve.VmLegacyArgs;
import io.muehlbachler.pulumi.proxmoxve.inputs.VmLegacyAgentArgs;
import io.muehlbachler.pulumi.proxmoxve.inputs.VmLegacyCloneArgs;
import io.muehlbachler.pulumi.proxmoxve.inputs.VmLegacyCpuArgs;
import io.muehlbachler.pulumi.proxmoxve.inputs.VmLegacyDiskArgs;
import io.muehlbachler.pulumi.proxmoxve.inputs.VmLegacyInitializationArgs;
import io.muehlbachler.pulumi.proxmoxve.inputs.VmLegacyInitializationDnsArgs;
import io.muehlbachler.pulumi.proxmoxve.inputs.VmLegacyInitializationIpConfigArgs;
import io.muehlbachler.pulumi.proxmoxve.inputs.VmLegacyInitializationIpConfigIpv4Args;
import io.muehlbachler.pulumi.proxmoxve.inputs.VmLegacyInitializationIpConfigIpv6Args;
import io.muehlbachler.pulumi.proxmoxve.inputs.VmLegacyInitializationUserAccountArgs;
import io.muehlbachler.pulumi.proxmoxve.inputs.VmLegacyMemoryArgs;
import io.muehlbachler.pulumi.proxmoxve.inputs.VmLegacyNetworkDeviceArgs;
import io.muehlbachler.pulumi.proxmoxve.inputs.VmLegacyOperatingSystemArgs;

public class App {
    public static void main(String[] args) {
        Pulumi.run(App::stack);
    }

    public static void stack(Context ctx) {
        var virtualMachine = new VmLegacy("vm", VmLegacyArgs.builder()
            .nodeName("pve1")
            .agent(VmLegacyAgentArgs.builder()
                .enabled(false)
                .trim(true)
                .type("virtio")
                .build())
            .bios("seabios")
            .cpu(VmLegacyCpuArgs.builder()
                .cores(1)
                .sockets(1)
                .build())
            .clone(VmLegacyCloneArgs.builder()
                .nodeName("pve1")
                .vmId(9000)
                .full(true)
                .build())
            .disks(VmLegacyDiskArgs.builder()
                .interface_("scsi0")
                .datastoreId("local-lvm")
                .size(32)
                .fileFormat("qcow2")
                .build())
            .memory(VmLegacyMemoryArgs.builder()
                .dedicated(1024)
                .build())
            .name("proxmox-vm")
            .networkDevices(VmLegacyNetworkDeviceArgs.builder()
                .bridge("vmbr0")
                .model("virtio")
                .build())
            .onBoot(true)
            .operatingSystem(VmLegacyOperatingSystemArgs.builder()
                .type("l26")
                .build())
            .initialization(VmLegacyInitializationArgs.builder()
                .type("nocloud")
                .datastoreId("local-lvm")
                .dns(VmLegacyInitializationDnsArgs.builder()
                    .domain("example.com")
                    .servers("1.1.1.1", "1.0.0.1")
                    .build())
                .ipConfigs(VmLegacyInitializationIpConfigArgs.builder()
                    .ipv4(VmLegacyInitializationIpConfigIpv4Args.builder()
                        .address("10.0.0.10/24")
                        .gateway("10.0.0.1")
                        .build())
                    .ipv6(VmLegacyInitializationIpConfigIpv6Args.builder()
                        .address("fd91:0812:a17f:6194::10/64")
                        .gateway("fd91:0812:a17f:6194::1")
                        .build())
                    .build())
                .userAccount(VmLegacyInitializationUserAccountArgs.builder()
                    .username("proxmox")
                    .password("PASSWORD")
                    .keys("SSH_PUBLIC_KEY")
                    .build())
                .build())
            .build());
    }
}
```

{{% /choosable %}}

{{< /chooser >}}
