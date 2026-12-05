## 9.9-0 - 2026-12-05

- [54fa80b](https://github.com/andygodish/packer-rocky-9/-/commit/54fa80bc9022b92c2c6f47749858c7ed48e4f6b8) chore(deps): update dependency rocky-minimal-x86_64 to v9.9 (#2)
- [ac7b408](https://github.com/andygodish/packer-rocky-9/-/commit/ac7b408506ef41ce07e929abaaaa3527f73e3076) Install nfs-utils in Rocky base template

## 9.8-1 - 2026-12-04

- [ac7b408](https://github.com/andygodish/packer-rocky-9/-/commit/ac7b408506ef41ce07e929abaaaa3527f73e3076) Install nfs-utils in Rocky base template

## 9.8-0 - 2026-10-22
- [d745be9](https://github.com/andygodish/packer-rocky-9/-/commit/d745be98676faee8725aa73cea151c0185fff01e) init: working template creation in proxmox node

- Initial Rocky Linux 9 Proxmox Packer template with minimal OS prerequisites.
- Add UEFI/q35, cloud-init, guest agent, SSH, chrony and firewalld with SELinux enforcing.
- Add temporary SSH build keys, image generalization, Renovate notifications and upver release workflows.
