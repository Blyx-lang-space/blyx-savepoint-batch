# Savepoint Batch

![Turquoise-browed motmot](vendor/savepoint_batch/assets/logo.png)

Control a nested transaction using a savepoint depth and reject outer commit before nested scopes close.

Data systems and queues · framework · 0.1.3

Framework bird: Turquoise-browed motmot.

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-savepoint-batch](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-savepoint-batch.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-savepoint-batch)

## Drive the workflow

Start with `savepoint_batch_start()`. For each event call `savepoint_batch_step(snapshot, event, value)`, persist the returned snapshot, and dispatch `savepoint_batch_command(snapshot)` to your application’s adapter. The host owns I/O, event ordering, duplicate detection and durable command delivery. A matching event produces one command. Rejected events retain the phase and saved quantity. An invalid snapshot yields an empty vector.

The snapshot contains phase ID, saved quantity and last command ID. Event values are whole numbers from zero through one billion. In the table, **x** is the event value and **r** is the saved quantity. Rules match in listed order. To validate a whole history without running effects use `savepoint_batch_replay(events, values)`. It returns the final snapshot or an empty vector on rejection.

| Current phase | Event | Guard | Next phase | Command | New quantity |
|---|---|---|---|---|---|
| idle | begin | always | active | open_transaction | 0 |
| active | save | always | active | create_savepoint | r+1 |
| active | rewind | r>0 | active | rollback_savepoint | r-1 |
| active | merge | r>0 | active | release_savepoint | r-1 |
| active | commit | r=0 | done | commit_transaction | 0 |
| active | abort | always | done | rollback_transaction | 0 |

Phase IDs in order from zero: idle, active, done.

## Replay your own events

After installing the demo, run the following from its directory. Supply alternating event names and integer values. The command prints each requested action and exits with status 1 at the first rejected transition, or 2 for malformed arguments.

```sh
blyxc native-run main.blyx -- begin 0 save 0 rewind 0 commit 0
```

## Run this checkout

Run `blyxc native-run main.blyx` to reproduce `expected.txt`. Run `blyxc native-run checks.blyx` and compare the complete output with `checks-expected.txt`.

## Try the published project

```sh
nest demo savepoint_batch@0.1.2
blyxc native-run savepoint_batch-demo/main.blyx
```

Install with `nest add savepoint_batch@0.1.2` and import `vendor::savepoint_batch::savepoint_batch`.

Maintained by Rahul Chaube. [Blyx](https://www.blyx-lang.space) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Sponsor](https://github.com/sponsors/Rahulchaube1)

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/savepoint_batch/verify_install.blyx
```

On success it prints `savepoint_batch: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the package's state transitions, rejected inputs and replay.

To call the 15 checks from your own Blyx test program, import `vendor::savepoint_batch::verification` and call `savepoint_batch_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `savepoint_batch_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Resume a partially accepted event batch

Import `vendor::savepoint_batch::batch`. Pass the current state, an event list and a parallel numeric vector to `savepoint_batch_replay_chunk(state, events, values)`. The receipt is `[status, accepted, phase, saved, prior_action]`. Status 0 means every event was accepted. Status 1 identifies the first rejected event at the zero-based index `accepted`. Call `savepoint_batch_resume(receipt)` to recover the last accepted checkpoint, correct the failed event and submit the remaining input. Unequal input lengths return `[2, 0]`. Invalid starting states return `[3, 0]`.

Run `blyxc native-run vendor/savepoint_batch/batch_example.blyx` from an extracted Nest package. It accepts the `begin` event, stops at an unknown event and resumes from the checkpoint through `commit`. The final command is `commit_transaction`.

<!-- blyx-window-api -->
## Retry an overlapping event window

Import `vendor::savepoint_batch::window`. Start with `savepoint_batch_cursor()`, then pass the cursor, the first zero-based offset, the events and their values to `savepoint_batch_replay_window`. Store the returned cursor with your application checkpoint. Resending all or part of the same immutable stream skips every already accepted offset. Give each independent stream its own cursor.

The result contains status, the next absolute offset and the three fields of the framework's state. Status 0 accepts the window, 1 points to the first rejected event, 2 reports a gap and 3 reports an invalid range or unequal input lengths. Offsets fit exactly through 9,007,199,254,740,991. An invalid checkpoint yields an empty vector. The example replays 4 events twice and ends at offset 4 both times.
