# rex-rune

[Rex Rune](https://github.com/shuv1337/rex-rune), an unofficial client for
[Rex](https://www.superlogical.com/rex), is the desktop's terminal. `mise run tools` installs
the client and, when `~/.local/bin/rex` is missing, a Rex server for your own account: no root,
and a systemd user socket starts it on first use.

| Key               | Opens                                                    |
| ----------------- | -------------------------------------------------------- |
| `Mod+Space`       | a new Rex Rune window with a new local session in `~`    |
| `Mod+Shift+Space` | Ghostty, which still works when Rex does not             |

- Exiting the shell ends its session, but the window stays until you close it.
- Closing the window leaves the session running. `rex ls` lists sessions, `rex kill NAME` ends one.

## Hosts

Add a machine that runs a Rex server with Rex's own list, which Rex Rune follows while it is open:

```bash
rex hosts add LABEL ssh://user@host
```

It connects with your SSH config and never prompts, so `ssh host` must already work without a
password. Hosts are saved on this machine and stay out of the repo.

## Updating the server

mise updates the client but not the server. Run the installer again, then restart the server,
which ends every local session:

```bash
curl -fsSL https://pkgs.superlogical.com/rex/install.sh | sh -s -- --user
systemctl --user restart rex.service
```
