# disable_backlight

Installs a systemd service that turns off the laptop screen backlight at boot. Stopping the service turns it back on.

## Requirements

- Linux with systemd.
- A supported backlight device under `/sys/class/backlight/`.
- Root privileges (`become: true`).

## Variables

| Variable | Default | Description |
|---|---|---|
| `disable_backlight_device` | `intel_backlight` | Device name under `/sys/class/backlight/` |
| `disable_backlight_service_name` | `disable-backlight` | Name of the systemd unit |

## Example

```yaml
- hosts: laptops
  become: true
  roles:
    - disable_backlight
```

## Service

```bash
systemctl status disable-backlight
systemctl stop disable-backlight  # Restore backlight 
systemctl start disable-backlight # Disable backlight
```

## Notes

- Fails with a message if the backlight device doesn't exist.

