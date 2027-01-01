# Installing NGINX on an Azure Linux Virtual Machine with Cloud-Init

## Objective

Deploy an Ubuntu virtual machine in East US with cloud-init custom data that upgrades packages and installs NGINX on first boot, then validate the installation over SSH.

## Resources Created

- Virtual machine `VM-Init`, Standard_B2s, Ubuntu 24.04 LTS, East US
- Virtual network `vnet-eastus-1`, `172.16.0.0/16`, with subnet `snet-eastus-1`, `172.16.0.0/24`
- Public IP address `VM-Init-ip`, static Standard IPv4, `20.102.67.212`
- Network security group `VM-Init-nsg`
- Network interface `vm-init220`, private IP address `172.16.0.4`
- OS disk, 30 GB, Standard SSD LRS
- ARM template `template.json` at the repository root

## Implementation

### 1. Configure cloud-init custom data

Entered cloud-config custom data in the Advanced settings during virtual machine creation to upgrade packages and install the `nginx` package on first boot.

![Cloud-init custom data](images/01-cloud-init-custom-data.png)

### 2. Review the deployed resources

Reviewed the resource group to confirm `VM-Init`, `VM-Init-ip`, `VM-Init-nsg`, `vm-init220`, the OS disk, and `vnet-eastus-1` in East US.

![Resource group resources](images/02-resource-group-resources.png)

### 3. Inspect the virtual machine

Confirmed `VM-Init` was running Ubuntu 24.04 LTS with public IP address `20.102.67.212`.

![Virtual machine overview](images/03-virtual-machine-overview.png)

### 4. Connect over SSH

Connected to `VM-Init` over SSH at its public IP address and reached the Ubuntu 24.04.5 LTS shell prompt.

![Connect via SSH](images/04-connect-via-ssh.png)

## Validation

Ran `nginx -v` in the SSH session, which returned `nginx version: nginx/1.24.0 (Ubuntu)`, confirming cloud-init installed NGINX during provisioning.

![Verify NGINX version](images/05-verify-nginx-version.png)

## Key Learnings

- Cloud-init custom data during virtual machine provisioning
- Automated package upgrade and NGINX installation on first boot
- SSH access to an Azure Linux virtual machine
- Validating an installed package version from the shell
