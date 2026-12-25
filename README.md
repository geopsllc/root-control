# root-control

A single bash script that installs and manages a **Heartwood** relay and
forger (validator) for the IceRoot network on Linux x86-64. It is a community
tool, not affiliated with or endorsed by the IceRoot project. It follows the
official guides,
[Run a testnet node](https://docs.iceroot.com/network/run-a-testnet-node) and
[Validators](https://docs.iceroot.com/network/validators). Both were checked on
2026-12-13 against release `v0.2.0-testnet.1`.

- **Networks:** testnet (chain id 17668), Heartwood `v0.2.0-testnet.1` or
  later. From height 36,000 (protocol 3) upgraded nodes refuse peers below
  0.2.0, so older releases are refused; a node on 0.1 moves up with
  `update core`.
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
  - Each archive must match `SHA256SUMS`. For `v0.2.0-testnet.1` it must also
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
  Heartwood's own `heartwood update` checks the signed release channel and the
  ML-DSA-65 signature, swaps the binary and keeps the old one as
  `heartwood.prev`. The running node isn't touched by that.
  - **Restart:** if the update succeeded, it ends with the same restart as
    `restart safe`, between your forging slots (see Restart between slots). If
    the update failed, nothing is restarted: run `update core` again to retry.
  - **No slot to protect:** a host that runs only the relay or only the forger,
    or a validator without a seat, is restarted at once. What was stopped stays
    stopped, such as a forger whose keys now forge on another machine.
  - **Ctrl+C while it waits, or a refused restart:** the new release stays
    installed and the node runs on with the old one until you restart it.
  - **A release that doesn't start:** the previous one is put back and started.
  - `--backup-db` copies the database while the node is stopped for the
    restart. A copy that takes longer than the gap can cost a slot.
  - `--rollback` puts `heartwood.prev` back and restarts at once. A rollback to
    0.1 is refused once the relay is at height 36,000 or above.
  - `--sync-wait` is how long to watch the restart: 30 minutes by default.
  - **`milestones.json`:** from 0.2.1 on, Heartwood moves this file away itself
    and uses its built-in copy. Coming from 0.2.0, `update core` replaces the
    file with the one from the release's signed join bundle.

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
6. Runs `heartwood service install --role relay --passphrase-file`, then runs `systemctl --user enable --now heartwood-testnet-relay.service`.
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
root-control forger-enable --never-signed
```

- `configure-forger` writes `validators.json` with `heartwood config forger`.
  Check that the key id it prints equals the registered consensus key. It
  points the forger's `relays` at `127.0.0.1:17668` and this relay's node id.
- `forger-enable --never-signed` installs `heartwood-testnet-forger.service`
  with `--passphrase-file` and `--never-signed tice1...`, then enables it. Use
  the flag only for a validator that has never signed on this chain: you assert
  that, and the script asks you to confirm. The forger waits for a synced relay;
  its first signature writes the signing record, and after that the flag has no
  effect.
- Once a signing record exists, `forger-enable` without the flag rewrites the
  unit without `--never-signed`. A validator that signed before and lost its
  record is refused: follow the docs' recovery steps
  (`forger run --first-start-without-record`).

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
root-control forger-enable --never-signed
```

The relay needs no `validators.json` for a forger on another host. The docs advise a private link,
such as WireGuard, between the forger and its relays. They also advise keeping
consensus keys off relay-only hosts.

## Manage

| Command | What it does |
| --- | --- |
| `status [--doctor]` | Unit states, height, target, stage, synced, finalized height, genesis and chain id check, relay and forger status, signing record, and a doctor brief. The brief lists failures and warnings that aren't hidden, and leaves out UNKNOWN results: most are checks the doctor can't run as the node's user. `--doctor` prints the full doctor output |
| `logs [relay\|forger] [LINES]` | Follows the logs live, like `tail -f`: with no role, the relay and forger logs in one stream; with a role, only that one. Every line starts with its role, `[relay]`, `[forger]` or `[systemd]` (coloured on a terminal), in place of the journal's date and host. Heartwood's own timestamp follows the label. Add a number to print the last LINES lines and exit instead. Reads the journal, or `~/.local/state/heartwood/<net>/*-current.log` without systemd |
| `start\|stop\|restart [relay\|forger\|all]` | Start order is relay, then forger. Stop order is forger, then relay |
| `restart safe [dry]` | Restarts the relay and the forger between your forging slots, then shows each startup step until new blocks arrive. `dry` shows the slots and restarts nothing (see Restart between slots) |
| `update core [--tag TAG] [--backup-db] [--sync-wait S] [--rollback]` (or `upgrade`) | Does nothing if that release is already installed. Otherwise updates Heartwood, then restarts it between your forging slots (see Update) |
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

### Restart between slots

`rcontrol restart safe` restarts the relay and the forger at a moment when your
validator has no forging slot coming up. It runs only when you type it,
or at the end of an `update core` you started.

- **When it restarts:** the last block is current and not your own, and your
  next slot is at least 60 seconds plus 2 slots away. A restart took 20 to 32
  seconds on a small server. `ROOT_CONTROL_RESTART_GAP` changes the 60 seconds.
- **What it counts on:** only the forging order of the current round, which the
  relay reports and which no longer changes. Once your slot has passed, it
  counts the time to the end of the round. The wait is usually under 2 minutes.
- **When it refuses:** the relay or the forger isn't running on this host, the
  API doesn't answer, the last block's producer isn't the one the order names,
  or your validator has no seat.
- **Ctrl+C:** before the restart it cancels. After it, it only stops watching.

`rcontrol restart safe dry` lists your next slots and what it would do now, and
restarts nothing. Slots of later rounds are marked `~`: they are expected, as
votes can still change them.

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
| `~/.local/bin/heartwood.prev`, `~/.local/share/heartwood/update/<tag>/` | Previous binary and downloads of `heartwood update` |

Environment overrides: `ROOT_CONTROL_NETWORK`, `ROOT_CONTROL_NODE_PASS`,
`ROOT_CONTROL_CONSENSUS_PASS`, `ROOT_CONTROL_FIREWALL=skip` (never touch ufw) and `NO_COLOR`.
Pass `--yes` to answer yes to every prompt.

## Status

Version 0.1, testnet only.

- **Tested:** shellcheck; a throwaway amd64 Ubuntu 24.04 container with the
  real `v0.1.0-testnet.1` release (before older releases were dropped); and a real Ubuntu server running the whole
  relay path (`install-relay` with systemd, linger and ufw, then `status`,
  `logs`, `log-level`, `restart`, `node-id`, `backup`, `doctor-ignore`, the
  alias, `update`, `update self`, and `update core` when the newest release
  is already installed). `status` and `logs` were also run against a live
  relay and signing forger on `v0.1.0-testnet.7`; a real 0.1.7 to 0.2.0
  `update core` with the `milestones.json` swap in a throwaway home. `forger-enable` (with and
  without `--never-signed`) was run in a throwaway home with systemd stubbed.
  `restart safe dry` ran on a live validator, its slot calculation matched 599
  of 599 forged blocks, and `restart safe` and the end of
  `update core` ran against a simulated node.
- **Not tested yet:** `restart safe` and the new `update core` on a live
  validator; `forger-enable` starting a real first-time forger;
  `update core` installing a new release, and `--rollback`; split hosts
  on a real network; and a reboot.

## License

MIT
