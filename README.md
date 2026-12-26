# Manage Upgrades

An Ansible role for upgrading packages and configuring unattended upgrades on Debian, Ubuntu, and RedHat-family Linux systems.

## Supported platforms

- Debian
- Ubuntu
- RedHat-family systems
  - dnf on distribution major versions 8 and newer
  - yum on distribution major versions older than 8

## Requirements

- Ansible 2.9 or newer
- Privilege escalation when package or system configuration changes are required
- Network access to configured package repositories

Reboots are never implied by a successful package upgrade. Set `doupgrade` explicitly to allow the role to reboot a host after it detects a required reboot.

## Role variables

### Upgrade and reboot

| Variable | Default | Description |
| --- | --- | --- |
| `doupgrade` | `false` | Set to `true`, `yes`, `1`, or `YES` to reboot hosts that require it. |
| `ansible_become` | `true` | Use privilege escalation for package and configuration changes. |

### dnf-automatic

| Variable | Default | Description |
| --- | --- | --- |
| `dnf_automatic_manage` | `false` | Enable dnf-automatic configuration and timer management. |
| `dnf_automatic_template` | `automatic.conf.j2` | dnf-automatic configuration template. |
| `dnf_automatic_timer` | `dnf-automatic.timer` | Systemd timer unit name. |
| `dnf_automatic_timer_state` | `started` | Desired timer service state. |
| `dnf_automatic_timer_enabled` | `true` | Whether the timer is enabled at boot. |

### APT unattended upgrades

| Variable | Default | Description |
| --- | --- | --- |
| `unattended_cache_valid_time` | `3600` | Maximum apt cache age in seconds. |
| `unattended_package_blacklist` | `[]` | Packages excluded from unattended upgrades. |
| `unattended_only_on_ac_power` | `false` | Install and configure AC-power-only unattended upgrades. |
| `unattended_mail` | `false` | Address that receives unattended upgrade mail. |
| `unattended_mail_only_on_error` | `false` | Send mail only when an error occurs. |
| `unattended_remove_unused_dependencies` | `false` | Remove unused dependencies after unattended upgrades. |
| `unattended_remove_new_unused_dependencies` | `true` | Remove newly unused dependencies after unattended upgrades. |
| `unattended_automatic_reboot` | `false` | Enable automatic reboot in the unattended-upgrades configuration. |
| `unattended_automatic_reboot_time` | `false` | Optional unattended-upgrades reboot time. |

See `defaults/main.yml` for the complete list of unattended-upgrades and dnf-automatic options.

## Example playbook

```yaml
- hosts: servers
  gather_facts: true
  any_errors_fatal: true
  serial: 1
  vars:
    doupgrade: false
  roles:
    - role: ansible-role-manage-upgrades
```

To allow a reboot only after the role detects that one is required:

```yaml
- hosts: servers
  gather_facts: true
  serial: 1
  vars:
    doupgrade: true
  roles:
    - role: ansible-role-manage-upgrades
```

## Behavior

- Debian/Ubuntu hosts receive unattended-upgrades configuration.
- Debian-family hosts use `/var/run/reboot-required` to detect reboot requirements.
- RedHat-family hosts use `/usr/bin/needs-restarting -r` to detect reboot requirements.
- apt, dnf, and yum package upgrades are selected automatically from gathered OS facts.
- dnf-automatic is installed and configured only when `dnf_automatic_manage` is enabled.

## Testing

Run the syntax check from the test directory:

```bash
cd tests
ansible-playbook -i inventory --syntax-check test.yml
```

Run the localhost role test in check mode:

```bash
cd tests
ansible-playbook -i 'localhost,' --check \
  -e 'ansible_connection=local doupgrade=no ansible_become=false' \
  test.yml
```

Check mode does not make persistent package or configuration changes.

## Dependencies

This role has no external Ansible role dependencies.

## License

BSD-3-Clause

## Author

Tobias Kern, linux system administrator
