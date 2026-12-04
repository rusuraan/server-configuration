# ignore_lid_switch

Configures `systemd-logind` to ignore the laptop lid switch, so closing the lid doesn't suspend the machine. Intended for laptops used as servers.

## Requirements

- A Linux system using `systemd-logind`.
- Root privileges (`become: true`).

## How it works

The role installs a logind drop-in at `/etc/systemd/logind.conf.d/<ignore_lid_switch_dropin_name>` containing `HandleLidSwitch=ignore`, then signals `systemd-logind` to re-read its config.

## Variables

| Variable | Default | Description |
|---|---|---|
| `ignore_lid_switch_dropin_name` | `99-ignore-lid-switch.conf` | File name of the logind drop-in |

## Example

```yaml
- hosts: laptops
  become: true
  roles:
    - ignore_lid_switch
```

## Notes

- Creates `/etc/systemd/logind.conf.d/` if it doesn't exist.
