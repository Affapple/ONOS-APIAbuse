# Running the VM: start, test, stop

Every command runs **on the laptop, from the project root**. `tools/vm.sh '<cmd>'` runs a
command on the VM over SSH. Do not add `# comments` after a command: interactive zsh does not
treat them as comments.

| What | Where |
|---|---|
| VM | VirtualBox machine `Mininet-VM` (user `mininet`, password `mininet`) |
| SSH | `localhost:2222` (used by `tools/vm.sh` and `tools/vm-cp.sh`) |
| ONOS REST / GUI | `http://localhost:8181/onos/v1`, `http://localhost:8181/onos/ui` (`onos` / `rocks`) |
| ONOS | Docker container `onos` on the VM (ONOS 2.7) |
| Project on the VM | `~/project` (`harness/`, `scenarios/`, `topology/`, `results/`) |

Everything that changes ONOS or the topology must run under the lock `/tmp/sdn-onos.lock`
(`flock`), so that it never collides with a running measurement.

---

## 1. Start the VM

```bash
VBoxManage startvm "Mininet-VM" --type headless
until tools/vm.sh true 2>/dev/null; do sleep 5; done; echo up
```

## 2. Start ONOS

The container does not start by itself after a reboot.

```bash
tools/vm.sh 'sudo docker start onos'
tools/vm.sh 'until [ "$(curl -s -o /dev/null -w %{http_code} -u onos:rocks localhost:8181/onos/v1/applications)" = 200 ]; do sleep 3; done; echo onos ready'
```

## 3. Check the gateway (normally survives a restart)

```bash
tools/vm.sh 'curl -s -u onos:rocks localhost:8181/onos/v1/applications/lu.uni.sdn.api_gateway | grep -o "\"state\":\"[A-Z]*\""; curl -s -o /dev/null -w "tenants registry: %{http_code}\n" -u onos:rocks localhost:8181/onos/v1/network/configuration/apps/lu.uni.sdn.api_gateway/tenants'
```

Expected: `"state":"ACTIVE"` and `tenants registry: 200`. If not, reinstall the app and push the
tenant registry (uses `gateway/target/*.oar`; build it first if it is missing):

```bash
gateway/scripts/deploy.sh
```

## 4. Start the topology

```bash
tools/vm.sh 'flock /tmp/sdn-onos.lock -c "~/project/topology/mnctl.sh start --static-arp && ~/project/topology/mnctl.sh discover 120"'
```

It must end with **`MATCH`** (ONOS sees 3 switches, 4 links, 4 hosts). Check it at any time with
`tools/vm.sh '~/project/topology/mnctl.sh status'`.

If it says `leftover OVS bridge(s): s1 s2 s3`, the VM was switched off while the topology was
running. Clean up first, then start:

```bash
tools/vm.sh 'flock /tmp/sdn-onos.lock -c "~/project/topology/mnctl.sh clean && ~/project/topology/mnctl.sh start --static-arp && ~/project/topology/mnctl.sh discover 120"'
```

---

## 5. Run the tests

### Deploy the scripts (after any change to `harness/` or `scenarios/`)

Commit first: every run records the git commit and whether the tree was dirty.

```bash
harness/deploy.sh
```

### Quick manual try (no measurement, seconds)

For developing or debugging a scenario, run it directly against the gateway:

```bash
tools/vm.sh 'cd ~/project/scenarios && python3 s3_semantic.py --target gw --duration 10 --out /tmp/try.csv && tail -5 /tmp/try.csv'
```

The ONOS configuration (C1/C2/C3) is whatever the last run left, normally C3. To set one
explicitly: `tools/vm.sh '~/project/harness/config.sh C2'`.

### Measured runs (the evaluation matrix)

One run takes about 3.7 min: setup with an ONOS restart (~45 s), CPU settle (~20 s), lead-in
(~30 s), measurement (120 s), restore. Start the matrix detached, so it survives the SSH session:

```bash
tools/vm.sh 'CONFIGS="C1 C2 C3" WORKLOADS_TO_RUN="baseline S1 S2 S3 S4" REPS=2 setsid nohup ~/project/harness/matrix.sh > ~/project/results/matrix.log 2>&1 < /dev/null &'
```

Narrow it with the variables, e.g. `CONFIGS=C2` or `WORKLOADS_TO_RUN="S1 S2"`. Follow progress:

```bash
tools/vm.sh 'grep -E "^=== " ~/project/results/matrix.log'
```

It ends with `=== matrix done, 0 invalid run(s)`. If runs are invalid, start the same command
again: valid runs are skipped and only the missing ones are redone. To **re-measure** a cell
that already has valid runs, move its directory aside first, on the VM and locally, e.g.
`results/C2` to `results/_attic/<name>`.

Do not touch ONOS while the matrix runs: no GUI, no restarts, no `deploy.sh`.

### Collect the results

```bash
harness/fetch.sh
python3 harness/aggregate.py
cp results/summary/summary.md results.md
```

`aggregate.py` reads every `results/C*/<workload>/<rep>/` and skips invalid runs.

---

## 6. Stop the machine

Stop in this order, so that Mininet leaves no bridges behind and ONOS closes its store cleanly.
Switching the VM off while ONOS runs can corrupt the store (see Troubleshooting).

```bash
tools/vm.sh 'pgrep -f harness/matrix.sh >/dev/null && echo "MATRIX STILL RUNNING" || echo idle'
tools/vm.sh 'flock /tmp/sdn-onos.lock -c "~/project/topology/mnctl.sh stop"'
tools/vm.sh 'sudo docker stop -t 60 onos'
VBoxManage controlvm "Mininet-VM" acpipowerbutton
```

Only continue past the first line if it prints `idle`. The last line asks the VM to shut down
cleanly (like pressing the power button); `VBoxManage showvminfo "Mininet-VM" | grep State` shows
`powered off` when it is done. If it is still running after a minute, shut it down from
inside instead: `tools/vm.sh 'sudo poweroff'`.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `config.sh: ABORT: topology not running` | topology not started after a boot | step 4 |
| `leftover OVS bridge(s): s1 s2 s3` | VM switched off with the topology running | `mnctl.sh clean`, step 4 |
| `discover` does not print `MATCH` | ONOS has not seen all switches/hosts yet | run the `discover` line again; if it persists, `mnctl.sh stop`, `clean`, start |
| `POST config -> 500`, GUI shows HTTP 500, ONOS log has `ConsistentMapException` / `State machine operation failed` | ONOS's internal store was corrupted by an unclean power-off | reset the store (below), then steps 3-4 |
| `waiting for /tmp/sdn-onos.lock` | normal: printed just before a run takes the lock | wait; if nothing happens for minutes, check `sudo fuser -v /tmp/sdn-onos.lock` on the VM |
| GUI works but shows nothing | browser has a stale session | private window, or clear cookies for `localhost:8181` |

**Resetting the ONOS store.** This moves the store aside (it is kept as `db.corrupt`). Active apps
and Karaf accounts are kept; the tenant registry, gateway settings, flows and hosts are lost, and
steps 3 (`gateway/scripts/deploy.sh`) and 4 restore them.

```bash
tools/vm.sh 'flock /tmp/sdn-onos.lock -c "sudo docker stop onos && U=\$(sudo docker inspect onos --format {{.GraphDriver.Data.UpperDir}})/root/onos/apache-karaf-4.2.14/data && sudo rm -rf \$U/db.corrupt && sudo mv \$U/db \$U/db.corrupt && sudo docker start onos"'
```

Then wait for ONOS (step 2), run `gateway/scripts/deploy.sh`, and run the `discover` line from
step 4.

See also `harness/NOTES.md` (what each harness file does, validity rules, metric sources).
