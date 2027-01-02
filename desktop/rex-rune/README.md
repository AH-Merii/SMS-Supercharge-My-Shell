# rex-rune

[Rex Rune](https://github.com/shuv1337/rex-rune), an unofficial client for
[Rex](https://www.superlogical.com/rex), is the desktop's terminal. `mise run tools` installs
the client and, when `~/.local/bin/rex` is missing, a Rex server for your own account: no root,
and a systemd user socket starts it on first use.

| Key               | Opens                                                    |
| ----------------- | -------------------------------------------------------- |
| `Mod+Space`       | a new Rex Rune window with a new local session in `~`    |
| `Mod+I`           | the [machines dashboard](#machines-dashboard)            |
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

## Machines dashboard

`rex-machines` shows the health of this machine and every host in `rex hosts list`: reachable or
not, uptime, CPU, memory, disk, temperature, GPU, and the main services. A host added to or removed
from Rex appears or goes within 30 seconds.

| Command             | Does                                                                   |
| ------------------- | ---------------------------------------------------------------------- |
| `rex-machines open` | opens its own Rex Rune window, or focuses the one already open         |
| `rex-machines`      | runs in the current terminal: `q` quits, `r` refreshes, arrows scroll  |
| `rex-machines once` | prints one reading, with exit status 1 when something needs attention  |

- **Red** needs fixing: cannot connect, a main service is down, or disk, memory or temperature is at
  its limit. The tab in Rex also shows an error. **Yellow** is worth a look: getting close to a
  limit, another failed service, or a restart in the last day without a clean shutdown.
- It only reads, needs no admin rights, and installs nothing. Each host needs Linux, bash and an
  `ssh://` address, and gets one SSH connection that stays open.
- Closing the window leaves it running in the `Machines` session. `q` stops it.
- Limits and the list of services are at the top of the script. Services a machine lacks are left out.

## Updating the server

mise updates the client but not the server. Run the installer again, then restart the server,
which ends every local session:

```bash
curl -fsSL https://pkgs.superlogical.com/rex/install.sh | sh -s -- --user
systemctl --user restart rex.service
```
