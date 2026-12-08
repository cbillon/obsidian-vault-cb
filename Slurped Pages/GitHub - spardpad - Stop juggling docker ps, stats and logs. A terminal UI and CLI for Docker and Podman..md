---
link: https://github.com/spar/dpad
site: GitHub
excerpt: Stop juggling docker ps, stats and logs. A terminal UI and CLI for Docker and Podman. - spar/dpad
twitter: https://twitter.com/@github
slurped: 2026-12-08T14:19
title: "GitHub - spar/dpad: Stop juggling docker ps, stats and logs. A terminal UI and CLI for Docker and Podman."
tags:
  - docker
  - cli
  - tui
  - ch
---

[![dpad logo](https://github.com/spar/dpad/raw/main/docs/images/logo.svg)](https://github.com/spar/dpad/blob/main/docs/images/logo.svg)

### Stop juggling `docker ps`, `stats` and `logs`.

[](https://github.com/spar/dpad#stop-juggling-docker-ps-stats-and-logs)

One screen to rule them all, for Docker and Podman.

`dp` adds live stats with sparklines, multi-container logs, Compose project controls,  
a map of your reverse proxy routes and networks, and a full-screen terminal UI.  
Anything it doesn't enhance goes straight to `docker`, or to `podman` where Docker isn't installed.

[![Latest release](https://camo.githubusercontent.com/a206ce17403afe7f99331629ad177dc58cd182a3d9c03f6f73491f6e393ca3c9/68747470733a2f2f696d672e736869656c64732e696f2f6769746875622f762f72656c656173652f737061722f64706164)](https://github.com/spar/dpad/releases/latest) [![CI](https://github.com/spar/dpad/actions/workflows/ci.yml/badge.svg)](https://github.com/spar/dpad/actions/workflows/ci.yml) [![OpenSSF Scorecard](https://camo.githubusercontent.com/685affcab5435e53233b35d0564c832c3078b7a1d31f184acaa04cba9db57e9a/68747470733a2f2f6170692e73636f7265636172642e6465762f70726f6a656374732f6769746875622e636f6d2f737061722f647061642f6261646765)](https://scorecard.dev/viewer/?uri=github.com/spar/dpad) [![macOS, Linux and Windows](https://camo.githubusercontent.com/033a8a4f0670711b346c81d2d14faa575f0d367a9d1a6089faae4ae845cc1610/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f706c6174666f726d2d6d61634f532532302537432532304c696e757825323025374325323057696e646f77732d696e666f726d6174696f6e616c)](https://camo.githubusercontent.com/033a8a4f0670711b346c81d2d14faa575f0d367a9d1a6089faae4ae845cc1610/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f706c6174666f726d2d6d61634f532532302537432532304c696e757825323025374325323057696e646f77732d696e666f726d6174696f6e616c) [![Works with Docker and Podman](https://camo.githubusercontent.com/1cf8db8193c31869af5e65e772cce10f032202015dc26c2a6094d7231e5b89cb/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f776f726b73253230776974682d446f636b6572253230253743253230506f646d616e2d696e666f726d6174696f6e616c)](https://github.com/spar/dpad#with-podman) [![GPL-3.0 license](https://camo.githubusercontent.com/4c6c9bdd1ad32ffb99c18c0adc985f8226037c65285bf7049b2de38eb17320e3/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f6c6963656e73652d47504c2d2d332e302d626c7565)](https://github.com/spar/dpad/blob/main/LICENSE) [![Built with Bubble Tea](https://camo.githubusercontent.com/2b9f5bb7df49eb2c11ad387467df73a88715ac3e70a3529f9fd530df1a92653e/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f6275696c74253230776974682d427562626c652532305465612d666635663837)](https://github.com/charmbracelet/bubbletea) [![Sponsor](https://camo.githubusercontent.com/78b7c314533365037350649a3ee3c706743679662833cfb82bd667775ed36d26/68747470733a2f2f696d672e736869656c64732e696f2f6769746875622f73706f6e736f72732f737061723f6c6162656c3d73706f6e736f72266c6f676f3d67697468756273706f6e736f727326636f6c6f723d656134616161)](https://github.com/sponsors/spar)

brew install spar/tap/dpad

No Homebrew, or on Windows? [Install](https://github.com/spar/dpad#install) has a one-line command for every platform.

**[Install](https://github.com/spar/dpad#install) · [Quick start](https://github.com/spar/dpad#quick-start) · [Features](https://github.com/spar/dpad#features) · [Commands](https://github.com/spar/dpad#commands) · [Compared with other tools](https://github.com/spar/dpad#compared-with-other-tools) · [Docs](https://github.com/spar/dpad#documentation)**

[![dp terminal UI: live CPU graphs on the Containers tab, the Stats and Projects tabs, reviewing a Compose file edit, then following a Compose project's logs and filtering them by regex, the container details and the Map of proxy routes and networks](https://github.com/spar/dpad/raw/main/docs/images/demo.svg)](https://github.com/spar/dpad/blob/main/docs/images/demo.svg)

## Install

[](https://github.com/spar/dpad#install)

dpad needs a running Docker engine or Podman. It uses the `docker` CLI when it's installed and `podman` otherwise. Every method installs both `dpad` and the short `dp` command. Pick one line:

|Platform|Method|Command|
|---|---|---|
|macOS, Linux|[Homebrew](https://github.com/spar/dpad#homebrew)|`brew install spar/tap/dpad`|
|macOS, Linux, WSL2|[Install script](https://github.com/spar/dpad#install-scripts)|`curl -fsSL https://dpad.sh/install \| sh`|
|Windows|[Scoop](https://github.com/spar/dpad#scoop)|`scoop bucket add spar https://github.com/spar/scoop-bucket; scoop install spar/dpad`|
|Windows|[PowerShell script](https://github.com/spar/dpad#install-scripts)|`irm https://dpad.sh/install.ps1 \| iex`|
|Any|[Release archive](https://github.com/spar/dpad#release-archives), [`go install`](https://github.com/spar/dpad#from-source) or [source](https://github.com/spar/dpad#from-source)|see below|

Then run `dp`. To check the install, run `dp --version`.

### Homebrew

[](https://github.com/spar/dpad#homebrew)

brew install spar/tap/dpad

Upgrade with `brew upgrade dpad`.

### Scoop

[](https://github.com/spar/dpad#scoop)

scoop bucket add spar https://github.com/spar/scoop-bucket
scoop install spar/dpad

Upgrade with `scoop update dpad`.

### Install scripts

[](https://github.com/spar/dpad#install-scripts)

For machines without a package manager. Run the same command again to upgrade. The scripts detect amd64 or arm64, check the download against the release's SHA-256 checksum, and install for your user only.

# macOS, Linux or WSL2: installs into ~/.local/bin
curl -fsSL https://dpad.sh/install | sh

# Windows PowerShell: installs into %LOCALAPPDATA%\Programs\dpad and adds it to your PATH
irm https://dpad.sh/install.ps1 | iex

`dpad.sh/install` and `dpad.sh/install.ps1` redirect to [`scripts/install.sh`](https://github.com/spar/dpad/blob/main/scripts/install.sh) and [`scripts/install.ps1`](https://github.com/spar/dpad/blob/main/scripts/install.ps1) in this repository, so you can read them first. If your shell can't find `dp` after the macOS or Linux script, add `export PATH="$HOME/.local/bin:$PATH"` to your shell profile.

### Release archives

[](https://github.com/spar/dpad#release-archives)

Download the archive for your OS and CPU from [GitHub Releases](https://github.com/spar/dpad/releases/latest) (`.tar.gz` for macOS and Linux, `.zip` for Windows), check it against `SHA256SUMS` and put the `dpad` binary on your PATH.

Releases also carry signed build provenance. With the GitHub CLI you can check that an archive was built by this repository's release workflow:

gh attestation verify dpad-linux-amd64.tar.gz --repo spar/dpad

### From source

[](https://github.com/spar/dpad#from-source)

To build from source with **Go 1.26.7+**, run:

git clone https://github.com/spar/dpad.git
cd dpad
make install

Or install the latest release with Go. This puts only the `dpad` command in `$(go env GOPATH)/bin`, so add `alias dp=dpad` to your shell profile:

go install github.com/spar/dpad@latest

Shell completion, other install locations and troubleshooting are covered in [Running locally](https://github.com/spar/dpad/blob/main/docs/local-development.md).

## Quick start

[](https://github.com/spar/dpad#quick-start)

dp                    # full-screen TUI
dp ps -a              # colored, sortable ps
dp stats --sort mem   # live stats, biggest memory users first
dp logs -f api worker # Compose services or containers, one stream

Want something to look at? `make demo-up` starts four demo Compose projects (a web shop, a monitoring stack and a homelab behind Traefik and Caddy, about 20 containers) that exercise every feature (busy CPUs, memory near its limit, health checks, crash loops, JSON and logfmt logs, proxy routes). `make demo-down` removes them.

### With Podman

[](https://github.com/spar/dpad#with-podman)

`dp` works with Podman through its Docker-compatible API socket, rootful or rootless, locally or over SSH. On Linux, enable the socket once and run `dp`; it finds the Podman socket by itself when there is no Docker one:

systemctl --user enable --now podman.socket
dp

On a Mac, Podman runs in a `podman machine` VM. Point `dp` at its socket:

export DOCKER_HOST=unix://$(podman machine inspect --format '{{.ConnectionInfo.PodmanSocket.Path}}')
dp

Projects started with podman-compose are updated, edited and taken down with podman-compose. To run the demo on Podman, start each project with it:

for p in edge bookshop monitoring homelab; do (cd testenv/$p && podman-compose up -d); done

Rootful sockets, SSH servers and the differences from Docker are in [Using dpad with Podman](https://dpad.sh/docs/podman/).

## Why dp

[](https://github.com/spar/dpad#why-dp)

`docker ps` and `docker stats` are fine for a quick look. Once you run more than a handful of containers, you start piping through `grep`, opening one terminal per `docker logs -f`, and re-running commands to see what changed. `dp` keeps the commands you already know and fills those gaps:

||`docker`|`dp`|
|---|---|---|
|Colored container states and a health column||✓|
|Sort `ps`, `images` and `stats` by any column||✓|
|Live CPU and memory graphs on every running container in the list||✓|
|CPU and memory bars, plus two-minute sparklines||✓|
|Network and disk throughput per second|totals only|✓|
|Logs from several containers interleaved, with level highlighting|one container¹|✓|
|Regex filter over buffered logs, with match highlighting, and saving what you see to a file||✓|
|Compose projects: grouped stats, project logs, start/stop/restart, image updates|per project dir¹|✓|
|Marks on services whose image has a newer version in the registry, or whose Compose file changed since they were created||✓|
|Edit a Compose file, check it and review the diff before saving, also over SSH||✓|
|Map of which domains reach which containers through Caddy, Traefik or nginx, and the networks between them||✓|
|Container details with environment (secrets masked), DNS names, aliases and labels|raw JSON|✓|
|Events timeline, volume and network usage, container shells, processes, files, image layers|separate commands|✓ in one UI|
|Copy a name, ID, IP or env value; open a published port in the browser, also over SSH||✓|
|Mark several containers, images, volumes or networks and act on them at once||✓|
|Prune with a list of exactly what will be removed, up to a full `system prune -a`||✓|
|Your own commands on a key, mouse support||✓|
|Every other command and flag|✓|✓ passed through|

¹ `docker compose logs` and `docker compose up` cover one project at a time, from its directory.

`dp` talks to the Docker Engine API directly and uses your existing contexts and `DOCKER_HOST`. Podman serves the same API, so the same features work there. Switching contexts inside `dp` does not change the Docker CLI's saved current context.

## Features

[](https://github.com/spar/dpad#features)

### Live stats you can sort and read at a glance

[](https://github.com/spar/dpad#live-stats-you-can-sort-and-read-at-a-glance)

[![Stats tab: containers sorted by CPU with usage bars, network rates, PIDs and a CPU and memory history panel for the selected container](https://github.com/spar/dpad/raw/main/docs/images/stats.svg)](https://github.com/spar/dpad/blob/main/docs/images/stats.svg)

- CPU and memory bars that turn yellow and red as usage climbs.
- Network RX/TX and disk read/write as **rates per second**; press `t` for cumulative totals.
- Sort by CPU, memory, network, disk, PIDs or name with `s`, reverse with `r`.
- CPU and memory **sparklines** for the selected container, with average and peak over the last two minutes.
- Compose projects collapse into one summary row (`v` toggles the flat view).
- Streams that stall or drop reconnect on their own; stale values show `—` instead of old numbers.

### Logs from a whole project in one stream

[](https://github.com/spar/dpad#logs-from-a-whole-project-in-one-stream)

[![Project log viewer following 18 containers, filtered with the regex (?i)error|warn and highlighting the matches](https://github.com/spar/dpad/raw/main/docs/images/logs.svg)](https://github.com/spar/dpad/blob/main/docs/images/logs.svg)

- Follow one container, several (`dp logs a b c`), or a whole Compose project (`enter` on a project row, or `dp logs <project>`).
- `dp logs` accepts container names and IDs, Compose service and project names, and unique name prefixes, so `dp logs web` works without typing `myapp-web-1`.
- Every container gets a stable color; stderr lines are marked with `┃`.
- Log levels are highlighted in plain text, JSON, logfmt and nginx formats.
- Press `/` to filter by regular expression. Matches are highlighted and new lines are filtered as they arrive.
- `w` wraps long lines and `t` shows timestamps.
- `ctrl+s` saves the lines on screen, filter applied, to a plain text file for a bug report.
- Project logs follow containers as they are scaled, recreated or restarted, and resume from the last timestamp after a reconnect.

### See how traffic reaches your containers

[](https://github.com/spar/dpad#see-how-traffic-reaches-your-containers)

[![Map screen: domains on the left wired to the Caddy and Traefik proxies, then to containers in the bookshop, monitoring and homelab Compose projects, with the shared edge and bookshop_default networks on the right](https://github.com/spar/dpad/raw/main/docs/images/map.svg)](https://github.com/spar/dpad/blob/main/docs/images/map.svg)

- `M` opens the Map: domains, reverse proxies, Compose projects and the networks they share, joined by wires.
- Routes are read from Caddy, Traefik, caddy-docker-proxy, Nginx Proxy Manager, SWAG, nginx-proxy and plain nginx, from labels or from the proxy's own config.
- `t` traces the selected container's routes and networks. `tab` switches to a routes list, which warns when a routed container is also published on a host port, and to a grid of containers by network.
- Narrower than 120 columns, the Map shows one container at a time with its routes, networks, addresses and peers.

`dp graph` saves the same map as one self-contained web page and opens it in your browser. Click a domain, proxy, container or network to trace its paths. `-f mermaid|d2|dot|json` writes it for other tools instead.

[![dp graph web page: domains, proxies, Compose projects and networks laid out in columns with the paths from one domain highlighted](https://github.com/spar/dpad/raw/main/docs/images/graph.png)](https://github.com/spar/dpad/blob/main/docs/images/graph.png)

### Everything else in one place

[](https://github.com/spar/dpad#everything-else-in-one-place)

|   |   |
|---|---|
|[![Containers tab with the host panel above the list, then braille CPU and memory graphs, colored states, uptime and a health dot for each container](https://github.com/spar/dpad/raw/main/docs/images/containers.svg)](https://github.com/spar/dpad/blob/main/docs/images/containers.svg)  <br>**Containers**  <br>The host panel on top shows the machine's CPU, memory, load and uptime next to what Docker uses (`t` hides it). Below it, live CPU and memory graphs for each running container, then state, uptime and ports in color, with a dot before the name for health. Start, stop, restart, pause, kill and remove with a confirmation; `e` opens a shell.|[![Projects tab grouping containers by Compose project and service](https://github.com/spar/dpad/raw/main/docs/images/projects.svg)](https://github.com/spar/dpad/blob/main/docs/images/projects.svg)  <br>**Compose projects**  <br>Grouped by project and service, with running and unhealthy counts. `↑` marks a service whose image has a newer version in the registry, and `≠` one whose Compose file changed since it was created. `u` previews and runs `pull` + `up -d`; `D` previews `compose down`.|
|[![Container details: overview, Compose info, networks with IPs and DNS names, environment with secrets masked, labels](https://github.com/spar/dpad/raw/main/docs/images/details.svg)](https://github.com/spar/dpad/blob/main/docs/images/details.svg)  <br>**Details**  <br>`d` turns `docker inspect` into sections: state, Compose info, each network with its IP, DNS names and aliases, ports, environment with secrets masked (`s` reveals them), labels, mounts and health checks. Two columns in a wide terminal, section tabs in a narrow one.|[![Events tab showing kill, stop, start, pause and restart events](https://github.com/spar/dpad/raw/main/docs/images/events.svg)](https://github.com/spar/dpad/blob/main/docs/images/events.svg)  <br>**Events**  <br>A live timeline of lifecycle and health events, filterable by container, project, service or event type.|
|[![Prune preview listing the stopped demo containers that would be removed](https://github.com/spar/dpad/raw/main/docs/images/prune.svg)](https://github.com/spar/dpad/blob/main/docs/images/prune.svg)  <br>**Prune**  <br>`X` lists the stopped containers, unused images, volumes, networks or build cache a prune would remove, or all of them at once like `docker system prune -a`, then removes exactly those after `y`.|[![Reviewing an edit to the demo Compose file: valid, the image change it makes, and a diff](https://github.com/spar/dpad/raw/main/docs/images/compose-edit.svg)](https://github.com/spar/dpad/blob/main/docs/images/compose-edit.svg)  <br>**Edit Compose files**  <br>`e` on a project opens its Compose file in the built-in editor, with YAML colors, find and go to line, or in your own editor. dpad checks the result with `docker compose config`, shows what changes and a diff, then saves it and can go straight on to an update. Works for projects on an SSH host too.|
|[![Settings screen listing the theme, Docker context, editor, CPU graph style, host panel, icons, mouse setting and config file](https://github.com/spar/dpad/raw/main/docs/images/settings.svg)](https://github.com/spar/dpad/blob/main/docs/images/settings.svg)  <br>**Settings**  <br>`o` lists the theme, Docker context, editor, CPU graph style (braille, bars, meter or off), host panel, proxy config, update check, icons, mouse setting and config file. `enter` on a row opens its picker or cycles the graph style, host panel, proxy config, update check or icon mode. Theme, editor, graph style, host panel, proxy config, update check and icons are saved to `config.yaml`; a context choice lasts for the session.|[![System screen with host and engine details, CPU, memory and disk usage, and a docker system df table](https://github.com/spar/dpad/raw/main/docs/images/system.svg)](https://github.com/spar/dpad/blob/main/docs/images/system.svg)  <br>**System**  <br>`I` shows the daemon's host and engine: OS, kernel, cores, memory, uptime and load, Docker and API versions, runtime, storage and cgroup drivers, CPU, memory and disk usage, and what `docker system df` reports, with reclaimable space. Over SSH it describes the server.|
|**Keys on the selected row**  <br>`y` copies its name, ID, image, IP or path, or any value in details, also over SSH. `w` opens a published port in the browser, through an SSH tunnel when the port is bound to the server's `127.0.0.1`. `T` lists the container's processes. `F` browses its files, even without a shell, and copies them in or out. `L` shows an image's layers with each build step's size and command. `space` and `ctrl+a` mark rows, so one key starts, stops or removes all of them after a single preview.|   |
|**Custom commands and mouse**  <br>Bind your own commands to keys in `~/.config/dpad/config.yaml`, run against the selected container or Compose project. Click tabs and rows, double-click to open, scroll with the wheel. See [Custom commands](https://github.com/spar/dpad/blob/main/docs/usage.md#custom-commands).|   |

The **Images**, **Volumes** and **Networks** tabs show which containers, running or stopped, use each image, volume or network. Press `c` to switch to another Docker context for the current session.

### A better `docker` for everyday commands

[](https://github.com/spar/dpad#a-better-docker-for-everyday-commands)

[![dp ps -a sorted by status, and dp logs interleaving three containers with highlighted log levels](https://github.com/spar/dpad/raw/main/docs/images/cli.svg)](https://github.com/spar/dpad/blob/main/docs/images/cli.svg)

The CLI commands keep Docker's flags and add sorting and color. Output stays plain when piped, when `NO_COLOR` is set, or with `--no-color`, so scripts keep working.

### Remote daemons over SSH

[](https://github.com/spar/dpad#remote-daemons-over-ssh)

DOCKER_HOST=ssh://me@server dp

`dp` opens one SSH tunnel to the remote socket and draws the UI locally, so moving through lists doesn't wait on the network. Your `~/.ssh/config`, agent and known hosts apply, rootless sockets work (`ssh://me@server/run/user/1000/docker.sock`), dropped connections reconnect in the background, and `e` edits a project's Compose file on the server through the same connection. The host panel and System screen read the server's `/proc` over SSH, so they show the server's CPU, memory, load and disk, not your laptop's. Details are in [Daemon connection](https://github.com/spar/dpad/blob/main/docs/usage.md#daemon-connection).

### Themes

[](https://github.com/spar/dpad#themes)

[![The Containers tab in the matrix theme: green text on black](https://github.com/spar/dpad/raw/main/docs/images/themes/matrix.svg)](https://github.com/spar/dpad/blob/main/docs/images/themes/matrix.svg)

dpad ships eleven color themes, from the default that follows your terminal's palette to matrix, amber CRT, black and white, high contrast and two light themes, including ink, black on white like an e-ink screen. Press `C` (or open settings with `o`) to preview them live and save your pick, or set `theme: matrix` in `config.yaml`. A theme is one YAML file, so you can write your own or contribute one. See the [gallery and theme guide](https://github.com/spar/dpad/blob/main/docs/themes.md).

All screenshots are real, unedited output from the bundled demo environment (`make demo-up`), captured with `make screenshots`.

## Commands

[](https://github.com/spar/dpad#commands)

|Command|What it adds over docker|
|---|---|
|`dp`|Full-screen TUI: Containers, Images, Stats, Projects, Events, Volumes and Networks tabs, with filtering, details, logs, shells and confirmed actions, plus the Map, System and Prune screens|
|`dp ps [-a] [-f name=value...] [--sort name\|created\|status] [-r]`|State colors (running, exited ok/error, paused, restarting), a health badge, and compact `8080→80/tcp` ports|
|`dp images [--sort size\|created\|name] [-r]`|Human sizes and a total-size footer; dangling images are dimmed|
|`dp stats [--sort cpu\|mem\|net\|io\|pids\|name] [-r] [--no-stream] [--totals]`|Live sorting, CPU/memory bars, network/disk throughput; `t` toggles rates and totals|
|`dp graph [-f html\|mermaid\|d2\|dot\|json] [-o FILE]`|Maps Compose projects, shared networks and reverse proxy routes (Caddy, Traefik, Nginx Proxy Manager, SWAG, nginx-proxy, nginx) as a self-contained web page, or as a graph for other tools. `M` shows the same map in the TUI|
|`dp themes`|Lists the color themes with a swatch of each; pick one with `--theme`, `DPAD_THEME` or `theme:` in `config.yaml`|
|`dp logs [-f] [-n N] [-t] [--since T] [--grep RE] TARGET...`|Accepts containers, Compose services and projects, and unique name prefixes. Interleaves containers with colored name prefixes, highlights log levels, marks stderr with `┃`, highlights `--grep` matches|

Sorts default to the natural direction for each key: biggest first for numbers, A to Z for names. `-r` reverses.

**Passthrough.** These go to `docker` unchanged, so you can type `dp` wherever you would type `docker`:

- Commands `dp` doesn't implement: `dp network ls`, `dp exec -it web sh`
- Flags `dp` doesn't implement: `dp ps --format '{{.Names}}'`, `dp ps -q`
- Docker global flags: `dp --context prod ps`
- `dp stats web db`, because docker already handles selecting containers

### Main TUI keys

[](https://github.com/spar/dpad#main-tui-keys)

|Key|Action|
|---|---|
|`tab` / `1`–`7`|switch tab|
|`↑↓` `j k` `pgup pgdn` `g G`|move|
|`/`|filter the current tab|
|`s` / `r`|cycle sort key / reverse|
|`enter`|follow logs of the selected container or Compose project|
|`d`|details|
|`e`|open a shell in the container|
|`w`|open the container's published port in the browser; over `ssh://` it uses the server's address, or an SSH tunnel for ports bound to `127.0.0.1`, which `x` in the picker closes (also from details)|
|`T`|the container's processes, like `docker top`, refreshed every 2 seconds (also from details)|
|`F`|browse the container's files, read text files, download them (`ctrl+s`) or upload from this computer (`u`); works without a shell in the container (also from details)|
|`L`|an image's layers: each build step's size, share and command, `enter` for the whole command (Images tab, also from image details)|
|`y`|copy the row's name, ID, image, IP or path, or a value in details, to the clipboard (works over SSH with OSC 52)|
|`S` / `x` / `R`|start / stop / restart, after a `y/N` confirmation|
|`P` / `K` / `D`|pause / kill / remove (`S` resumes a paused container)|
|`space` / `ctrl+a`|mark rows on Containers, Images, Volumes or Networks; the action keys then preview and act on all marked rows (`D` removes volumes and networks)|
|`e` on a project|edit its Compose file in the built-in editor or your own, check it, then save and update (Projects tab)|
|`D` on a project|preview and run `docker compose down`, keeping volumes unless you press `v` (Projects tab)|
|`u` / `U`|update the selected / all Compose projects: `pull`, then `up -d`, with live progress (Projects tab)|
|`N`|check registries for newer images now; `↑` marks them (dp also checks at start and every 6 hours)|
|`M`|the Map: proxy routes, Compose projects and shared networks|
|`I`|the System screen: host, engine and `docker system df`|
|`X`|preview a prune, then remove exactly what it lists|
|`c`|choose a Docker context|
|`C`|choose a color theme, previewed live|
|`o`|settings: theme, Docker context, editor, CPU graph style, host panel, proxy config, update check, icons, mouse, config file location|
|`ctrl+r`|refresh, and recheck Compose drift|
|`?` / `q`|help for the current view / quit|

The full key list and the behavior of each tab are in [docs/usage.md](https://github.com/spar/dpad/blob/main/docs/usage.md).

## Performance

[](https://github.com/spar/dpad#performance)

`dp` is built to stay responsive with hundreds of containers and to cost little while it sits open in a terminal tab.

**How it stays light**

- One Docker event subscription drives the container lists, Projects and the Events timeline. Bursts of events are coalesced into at most one list refresh per second.
- Stats updates are batched before redrawing, and the Containers tab redraws its CPU and memory graphs only for the rows on screen. Project grouping, rates and sparklines are computed from the same stream and add no Docker requests.
- Buffers have fixed limits: 5,000 log lines, 1,000 events, and 120 one-second history buckets (about 6 KiB) per container.
- The TUI renders at up to 120 frames per second, and frames that haven't changed write nothing. Over SSH, event and log redraws are batched further.

**Measured with the demo running (18 containers)**

||Result|
|---|---|
|Binary|13.6 MiB on linux/amd64, static and stripped (`CGO_ENABLED=0`)|
|Memory|about 28.5 MiB resident with the TUI open and live stats streaming|
|CPU|about 2% of one core in the same state, including the host usage rows (30-second average)|
|`dp ps -a`|101 to 103 ms, against 126 to 132 ms for `docker ps -a` (mean of 50 runs)|
|`dp images`|211 to 235 ms, against 226 to 246 ms for `docker images` (mean of 50 runs)|

**Microbenchmarks with 1,000 containers** (`go test -bench`)

|Operation|Time per op|
|---|---|
|Move the selection and redraw the Containers tab (140×40 terminal)|0.09 ms|
|Move the selection and redraw the Projects tab (100 projects)|0.13 ms|
|Apply a stats tick to the Containers tab with CPU and memory graphs, then redraw|0.23 ms|
|Redraw the Stats tab|0.04 ms|
|Apply a stats batch for 1,000 containers, then redraw (100 collapsed projects)|1.4 ms|
|Apply a stats batch for 1,000 containers, then redraw (flat view)|4.6 ms|
|Record one sparkline sample|14 ns, 0 allocations|
|Compute network and disk rates for one sample|40 ns, 0 allocations|

Measured on a 4-vCPU Intel Xeon @ 2.30 GHz Linux VM with Docker Engine 29.9 and Go 1.27.4, on 7 December 2026. Your numbers will differ; reproduce the benchmarks with `go test -run '^$' -bench . -benchmem ./internal/...`, or compare with an earlier release on your machine with `make perf BASE=<tag>`.

## Compared with other tools

[](https://github.com/spar/dpad#compared-with-other-tools)

[lazydocker](https://github.com/jesseduffield/lazydocker), [dry](https://github.com/moncho/dry), [ctop](https://github.com/bcicen/ctop), [oxker](https://github.com/mrjackwills/oxker) and [dtop](https://github.com/amir20/dtop) are all good terminal tools for Docker. This table covers where they differ from `dp`:

||dpad|lazydocker|dry|ctop|oxker|dtop|
|---|---|---|---|---|---|---|
|Also replaces `docker` commands in the shell|✓||||||
|Compose projects view|✓|✓|✓|||column only|
|Logs from several containers in one stream|any mix of containers, services and projects|per service or project|per service or project||||
|Search or filter logs|live regex filter||search||search||
|Save logs to a file|✓||||✓||
|Events timeline|✓ filterable||last 10 events||||
|Prune|✓ with a preview|✓|✓||||
|Act on several containers at once|✓ marked rows|bulk commands||||✓|
|Image layer history|✓|✓|✓||||
|Compose drift (file changed since the containers were created)|✓||✓||||
|Newer image in the registry|✓||||||
|Custom commands|✓|✓|||||
|Several hosts in one view||||||✓|
|Podman, including podman-compose projects|✓||||||
|Docker Swarm|||✓||||

Based on each project's README, docs and release notes as of 24 November 2026 (the Podman row as of 2 December 2026, the rows for saving logs, several containers, layers, drift and newer images as of 7 December 2026). An empty cell means the feature isn't documented there, not that it can't be done another way.

Each of them also does things `dp` doesn't. lazydocker has the largest community, attaches to containers and lets you replace the command behind each Compose action. dry manages Swarm. dtop watches several hosts in one table. ctop is a minimal `top` for containers, though its last release was v0.7.7 in March 2022. More tools are listed in [Awesome Docker](https://github.com/veggiemonk/awesome-docker#terminal).

## Documentation

[](https://github.com/spar/dpad#documentation)

Task guides and comparisons are on the website: [dpad.sh/docs](https://dpad.sh/docs/) and [dpad.sh/compare](https://dpad.sh/compare/). The reference lives here:

- **[Using dpad](https://github.com/spar/dpad/blob/main/docs/usage.md):** every tab, key and action, Compose updates, stats details, contexts and SSH.
- **[Themes](https://github.com/spar/dpad/blob/main/docs/themes.md):** the built-in themes, choosing one, writing your own, and the theme file format.
- **[Running locally](https://github.com/spar/dpad/blob/main/docs/local-development.md):** prerequisites for macOS, Linux and Windows, building, installing, troubleshooting.
- **[Demo environment](https://github.com/spar/dpad/blob/main/testenv/README.md):** what each demo container shows, plus a guided feature tour.
- **[Self-hosted CI runners](https://github.com/spar/dpad/blob/main/docs/self-hosted-runner.md):** running CI on your own Docker hosts with the shared runners from gh-private-runners.
- **[Package managers](https://github.com/spar/dpad/blob/main/docs/package-managers.md):** how releases update the Homebrew tap and Scoop bucket (and the AUR package once it is set up), and their one-time setup.

## Contributing

[](https://github.com/spar/dpad#contributing)

Issues and pull requests are welcome. Before opening a pull request:

make test vet lint

Tests use fakes rather than a live Docker daemon, so they run anywhere. Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) (`fix(stats): ...`, `feat(tui): ...`). [CONTRIBUTING.md](https://github.com/spar/dpad/blob/main/CONTRIBUTING.md) has the checklist, including how to add a theme, and [AGENTS.md](https://github.com/spar/dpad/blob/main/AGENTS.md) describes the code layout and conventions in more detail.

|Path|Contents|
|---|---|
|`cmd/`|cobra commands and passthrough routing|
|`internal/config/`|the optional `config.yaml`: settings and custom commands|
|`internal/docker/`|Engine API client, contexts, stats math, events, log streaming|
|`internal/render/`|styles from the active theme, ANSI-aware table, formatters, log-level highlighting|
|`internal/theme/`|loads and validates theme files|
|`internal/passthrough/`|runs the real `docker` (or `podman`) binary|
|`internal/sortx/`|sort keys shared by the CLI and the TUI|
|`internal/topology/`|the Map and `dp graph`: proxy routes, projects and networks|
|`themes/`|the built-in themes, one YAML file each|
|`internal/tui/`|the Bubble Tea app and its views|
|`testenv/`|demo Compose environment|
|`scripts/screenshots/`|regenerates the README images from the demo environment|
|`website/`|the dpad.sh site; edit `website/pages/` and run `make website`|

## Sponsoring

[](https://github.com/spar/dpad#sponsoring)

If dpad saves you time, you can support its development through [GitHub Sponsors](https://github.com/sponsors/spar).

## Acknowledgements

[](https://github.com/spar/dpad#acknowledgements)

`dp` is built on [Bubble Tea](https://github.com/charmbracelet/bubbletea), [Bubbles](https://github.com/charmbracelet/bubbles) and [Lip Gloss](https://github.com/charmbracelet/lipgloss) from Charm, [Cobra](https://github.com/spf13/cobra), and the [Moby](https://github.com/moby/moby) Engine API client.

## License

[](https://github.com/spar/dpad#license)

dpad is free software under the [GNU General Public License v3.0](https://github.com/spar/dpad/blob/main/LICENSE) (GPL-3.0-only), with the attribution and naming terms in [NOTICE](https://github.com/spar/dpad/blob/main/NOTICE). You can use, modify, fork and sell it, but anything you distribute that is based on dpad must be released under the same license with its source, keep the attribution, and use a different name. Earlier versions were published under the MIT License.