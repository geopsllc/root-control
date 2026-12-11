# root-control

A single bash script that installs and manages a **Heartwood** relay and
forger (validator) for the IceRoot network on Linux x86-64. It is a community
tool, not affiliated with or endorsed by the IceRoot project. It follows the
official guides,
[Run a testnet node](https://docs.iceroot.com/network/run-a-testnet-node) and
[Validators](https://docs.iceroot.com/network/validators). Both were checked on
2026-12-11 against release `v0.1.0-testnet.3`.

- **Networks:** testnet (chain id 17668). Mainnet is a placeholder that refuses
  to run until its release, genesis and seeds are published (planned
  2027-02-05). Fill in the `mainnet)` profile in `load_network()` then.
- **Layouts:** relay and forger on one box (the default), or on separate hosts.

## Safety rules the script keeps

- It refuses to run as root. Run it as the node's own user. `sudo` is used only
  for `ufw`, and only after you confirm.
- It never prints passphrases or key material, and never passes them on a command line.
  Heartwood reads them from `0600` passphrase files. You type a passphrase
  hidden, or the script generates one the way the docs do.
- Key files, passphrase files, `node-key.json`, `validators.json` and
  `app.json` are kept at `0600`, and config dirs at `0700`.
  `root-control fix-perms` resets them.
- Every download is checked three ways:
  - `SHA256SUMS` must carry a good GPG signature from the pinned IceRoot release
    key `53D39696212AC109D478F9E1F97F54EADC7EA44B`. The check uses a throwaway
    keyring, so your own GPG setup is not touched.
  - Each archive must match `SHA256SUMS`. For `v0.1.0-testnet.1` to `.3` it must also
    match the hashes pinned from the docs.
  - The binary must report `features: none`.
- The script refuses archives that contain links, absolute paths or `..`.
- Existing keys, configs and seeds are never overwritten. Every `app.json`
  edit leaves a timestamped `app.json.bak-*` beside it.

## Install

Clone it into your home folder as the node's own user, then run it once from a
terminal:

```bash
git clone https://github.com/geopsllc/root-control ~/root-control
```

```bash
~/root-control/root-control
```

The first run from a terminal adds an `rcontrol` alias to `~/.bashrc`, the way
core-control adds `ccontrol`, with tab completion for every command and option,
including the doctor's check ids for `doctor-ignore`. Open a new shell, or run
`source ~/.bashrc`, then use `rcontrol status`, `rcontrol logs` and so on.

- Runs without a terminal (cron, pipes, other tools) never touch `~/.bashrc`,
  and neither does a copy outside your home folder.
- `rcontrol alias remove` takes the block out again. It is marked
  `# >>> root-control >>>` in `~/.bashrc`.

## Update

It works like core-control's `update`:

```bash
rcontrol update
```

```bash
rcontrol update self
```

```bash
rcontrol update core
```

- `update` (or `update check`) only shows versions: the installed and available
  root-control (fetched from GitHub) and the installed and newest Heartwood
  release, each marked current or update available. It changes nothing.
- `update self` updates root-control with a fast-forward `git pull` in
  `~/root-control`, but only if GitHub has a newer version. It lists the new
  commits and refreshes the alias and tab completion. It refuses if you have
  local changes to tracked files.
- `update core [--tag TAG] [--backup-db] [--sync-wait S] [--rollback]`
  upgrades Heartwood, but only if the newest release (or `--tag`) is not the
  one installed.
  - **From `v0.1.0-testnet.3` on** it hands the work to Heartwood's own
    `heartwood update`. That checks the signed release channel and the
    ML-DSA-65 signature, swaps the binary and keeps the old one as
    `heartwood.prev`. It then restarts the running roles in the safe order:
    forger, relay, wait for sync, forger. It never starts a forger that was
    stopped. `--backup-db` stops the node, copies the database and then
    updates, because `heartwood update` has no database copy. `--rollback`
    puts `heartwood.prev` back.
  - **On `v0.1.0-testnet.1` or `.2`**, which have no `heartwood update`, it
    installs the new release by hand once, as the docs say: a GPG-verified
    download, then the stop, replace and start steps under Manage.
  - Either way, it stops a running first-start forger first, and refuses if
    that forger has already signed.

The server needs `git curl tar sha256sum jq gpg` and systemd. On Debian or Ubuntu:

```bash
sudo apt install git curl jq gnupg
```

## One box: relay and validator

```bash
root-control check
```

```bash
root-control install-relay
```

`install-relay` does the following, in order:

1. Downloads and verifies the newest testnet release, then installs it to `~/.local/bin/heartwood`.
2. Runs `heartwood config publish --network testnet` and sets the config dirs to `chmod 700`.
3. Puts the verified join bundle into `~/.config/heartwood/testnet/crypto`, after checking that `exceptions.json` is `{}`.
4. Writes `peers.json` with the three seeds.
5. Creates the node key and its 0600 passphrase file, then runs `heartwood config node-key`.
6. Runs `heartwood service install --role relay --passphrase-file` (on releases before `v0.1.0-testnet.3`, it adds `--passphrase-file` to ExecStart itself), then runs `systemctl --user enable --now heartwood-testnet-relay.service`.
7. Enables linger.
8. After you confirm, runs `ufw allow 17668/tcp`. Port 17669 is never opened.
9. Waits for the API and checks the genesis hash and chain id.

Then set up the validator:

```bash
root-control consensus-key
```

```bash
root-control keys
```

`keys` shows the node id, the key files and the `scp` lines that copy
`consensus-1.key` and `node.key` to your computer. Register the validator with
a wallet that supports IceRoot validator registration, using both key files and
their passphrases. The passphrase files are `~/heartwood-testnet-node.pass`
and `~/heartwood-testnet-consensus.pass`. Read them yourself on the server: the
script never prints them. Run `chmod 600` on the copies, and delete them after
you register.

Once the registration is on chain:

```bash
root-control configure-forger --address tice1...
```

```bash
root-control forger-first-start
```

- `configure-forger` writes `validators.json` with `heartwood config forger`.
  Check that the key id it prints equals the registered consensus key. It
  points the forger's `relays` at `127.0.0.1:17668` and this relay's node id.
  Until the forger runs, `heartwood doctor` warns `keys.stray`. That is expected:
  the relay itself never reads `validators.json`.
- `forger-first-start` runs `heartwood forger run --never-signed tice1...` once,
  as a transient user unit `heartwood-testnet-forger-first.service`. It keeps
  running after you log out. Use it only for a validator that has never signed
  on this chain. It signs once the validator is seated and its slot comes; block
  production starts 2026-12-11 18:00 UTC.

When `root-control status` shows `signing record: signed`, switch to the
permanent service:

```bash
root-control forger-enable
```

This stops the first-start unit and installs `heartwood-testnet-forger.service`
with `--passphrase-file`, then enables it.

## Split hosts

The relay host runs `install-relay`, as above.

On the forger host:

```bash
root-control install-forger-host
```

```bash
root-control consensus-key
```

Register in the wallet. The relay host's `root-control keys` gives its node id
and the `node.key` scp line. Then, still on the forger host:

```bash
root-control configure-forger --address tice1... --relay RELAY_IP,17668,RELAY_NODE_ID
```

`--relay` takes one to three relays. Each must be a plain IP: host names are
refused.

On the relay host, admit the forger:

```bash
root-control allow-forger FORGER_IP
```

Back on the forger host:

```bash
root-control forger-first-start
```

Later, `root-control forger-enable`, as above. The docs advise a private link,
such as WireGuard, between the forger and its relays. They also advise keeping
consensus keys off relay-only hosts.

## Manage

| Command | What it does |
| --- | --- |
| `status [--doctor]` | Unit states, height, target, stage, synced, finalized height, genesis and chain id check, relay and forger status, signing record, and a doctor brief. The brief lists failures and warnings that aren't hidden, and leaves out UNKNOWN results: most are checks the doctor can't run as the node's user. `--doctor` prints the full doctor output |
| `logs [relay\|forger\|first] [LINES]` | Follows the logs live, like `tail -f`: with no role, the relay, forger and first-start logs in one stream; with a role, only that one. Every line starts with its role, `[relay]`, `[forger]`, `[forger-first]` or `[systemd]` (coloured on a terminal), in place of the journal's date and host. Heartwood's own timestamp follows the label. Add a number to print the last LINES lines and exit instead. Reads the journal, or `~/.local/state/heartwood/<net>/*-current.log` without systemd |
| `start\|stop\|restart [relay\|forger\|all]` | Start order is relay, then forger. Stop order is forger, then relay |
| `update core [--tag TAG] [--backup-db] [--sync-wait S] [--rollback]` (or `upgrade`) | Does nothing if that release is already installed. From `v0.1.0-testnet.3` on it runs `heartwood update --restart` (see Update). On older releases: a verified download, then stop forger, stop relay, optionally copy the database, replace the binary, start the relay, wait for sync, start the forger |
| `backup [DIR]` | A 0600 tarball of the key files, `node-key.json`, `validators.json`, `app.json`, `peers.json`, `.env` and `crypto/`, written to `~/heartwood-backups` |
| `log-level [LEVEL] [--file\|--all] [--no-restart]` | With no level, shows both levels. With a level, it sets the console level, which is what `logs` shows. `--file` sets instead the `-current.log` level, which the doctor reads; keep it at `info` or `debug`. `--all` sets both. It then offers to restart the running relay and forger so the level takes effect. Levels: debug, info, notice, warning, error, critical, alert, emergency |
| `doctor-ignore [CHECK...] [--remove]` | A per-host list of doctor checks whose warnings `status` leaves out, such as `host.resources` on a small test VM. Failures are always shown. With no check, it lists the hidden ones |
| `node-id`, `keys`, `fix-perms`, `doctor [ARGS]` | Helpers |
| `update [check\|self]`, `alias [remove]` | root-control itself: see Install and Update |

The backup leaves out two things:

- **Passphrase files.** Store them apart from the archive.
- **The signing record.** The docs say never to restore an old one. A record
  moves only with its key, with the old forger stopped first.

Read the release announcement before running `update core`. It lists activation
heights and store layout changes.

## Files

| Path | What |
| --- | --- |
| `~/.local/bin/heartwood` | Binary |
| `~/.config/heartwood/testnet/` | Config, keys, `node-key.json`, `validators.json`, `app.json`, `peers.json`, `crypto/` |
| `~/.local/share/heartwood/testnet/` | Database and the forger signing record (`forger/signing-record-by-*`) |
| `~/heartwood-testnet-node.pass`, `~/heartwood-testnet-consensus.pass` | Passphrase files (0600). A `~/heartwood-node.pass` made by following the docs is used if present |
| `~/.config/systemd/user/heartwood-testnet-{relay,forger}.service` | Units |
| `~/root-control/` | This tool (a git clone) |
| `~/.config/root-control/testnet.env` | The script's own state: role, validator address, hidden doctor checks |
| `~/.config/root-control/completion.bash` | Tab completion for `rcontrol` |
| `~/heartwood-download/<tag>/` | Verified downloads |
| `~/.local/bin/heartwood.prev`, `~/.local/share/heartwood/update/<tag>/` | Previous binary and downloads of `heartwood update` (`v0.1.0-testnet.3` on) |

Environment overrides: `ROOT_CONTROL_NETWORK`, `ROOT_CONTROL_NODE_PASS`,
`ROOT_CONTROL_CONSENSUS_PASS`, `ROOT_CONTROL_FIREWALL=skip` (never touch ufw) and `NO_COLOR`.
Pass `--yes` to answer yes to every prompt.

## Status

Version 0.1, testnet only.

- **Tested:** shellcheck; a throwaway amd64 Ubuntu 24.04 container with the
  real `v0.1.0-testnet.1` release; and a real Ubuntu server running the whole
  relay path (`install-relay` with systemd, linger and ufw, then `status`,
  `logs`, `log-level`, `restart`, `node-id`, `backup`, `doctor-ignore`, the
  alias, `update`, `update self`, and `update core` when the newest release
  is already installed).
- **Not tested yet:** the forger steps, which need a registered validator after
  the 2026-12-11 launch; `update core` installing a new release, and
  `--rollback`, until a release after `v0.1.0-testnet.3` exists; split hosts
  on a real network; and a reboot.

## License

MIT
