<stating_the_obvious>

This was AI generated, but I went through and verified the entire doc
before posting.

</stating_the_obvious>

# APC Smart-UPS SUA1000 — Unexpected power loss following USB host shutdown

## Summary

While configuring an APC Smart-UPS 1000 to automatically shut down my
home server during a power outage, I discovered some rather surprising
behavior involving the UPS's USB interface.

Under certain conditions, the UPS appears to suspend an already-running
shutdown countdown when the computer connected to its USB port powers
down. The countdown appears to resume when the computer is powered
back on, potentially hours later.

The result is that a computer that has successfully performed a graceful
shutdown during a power outage can suffer an abrupt power loss shortly
after being restarted, even though utility power has long since been
restored.

I was eventually able to reproduce this behavior without interrupting
utility power at all.

I'm documenting my experiments here in case anyone else encounters
the same problem. I'd also be interested in hearing whether other APC
models or firmware versions exhibit similar behavior.

## Hardware and software

| Component | Details |
|---|---|
| UPS | APC Smart-UPS 1000 (SUA1000) |
| Manufacture date | May 6, 2004 |
| UPS firmware | 600.3.D |
| USB firmware | 1.5 |
| USB VID:PID | 051d:0002 |
| Battery replacement | August 2026 |
| Motherboard | Supermicro X9SCM-F |
| CPU | Intel Xeon E3-1230 V2 |
| Operating system | TrueNAS SCALE 25.10.8 |
| Network UPS Tools | 2.8.0 |
| Driver | usbhid-ups 0.47 |
| Subdriver | APC HID 0.98 |
| libusb | 1.0.26 |

The UPS is admittedly quite old. The batteries were recently replaced
and otherwise appear to be functioning normally.

Although I encountered this problem on TrueNAS, I have no particular
reason to believe it is specific to TrueNAS.

## Intended behavior

My objective was fairly straightforward.

1. Utility power fails.
2. The UPS switches to battery power.
3. After a configurable delay, the server initiates a graceful shutdown.
4. Other computers connected to the UPS are notified and shut down.
5. The server shuts down its VMs, containers, operating system, and powers off.
6. The UPS switches off its outlets to conserve battery power.
7. When utility power returns, the UPS restores power to its outlets.
8. The server automatically boots using its BIOS "Restore on AC Power
   Loss" setting.

This should allow the entire system to recover from a prolonged power
outage without manual intervention.

## Original symptoms

The computers would shut down gracefully as expected, but the UPS
would sometimes fail to switch off its outlets.

After restoring utility power and waiting considerably longer than the
configured shutdown delay, I would manually power on the server.

Shortly after the server booted, the UPS would abruptly switch off its
outlets, **cutting power to the running computers**.

Approximately a minute or two later, the UPS would restore power.

This happened repeatedly.

On one occasion, I waited over two hours between the original shutdown
command and manually restarting the server. The UPS still switched off
shortly after the server booted.

### Two particularly interesting incidents

The following timestamps were obtained from the Linux system journal.

| Event | Incident 1 | Incident 2 |
|---|---|---|
| UPS shutdown command issued | 12:58:55 | 13:34:31 |
| Manual server boot, first journal entry | 13:10:59 | 15:49:57 |
| Last journal entry before unexpected power loss | 13:12:36 | 15:51:06 |
| Subsequent automatic boot, first journal entry | 13:16:12 | 15:55:12 |
| Manual boot to automatic boot | 313 seconds | 315 seconds |

Despite dramatically different waiting periods before manually
restarting the server, the elapsed time between the manual boot and
the subsequent automatic boot was almost identical.

These timestamps are journal entries, not direct measurements of
relay operation, but the consistency made me suspect that restarting
the computer was somehow triggering or resuming the UPS shutdown
sequence.

## NUT configuration

The relevant portion of `ups.conf` was:

```ini
[ups]
    driver = usbhid-ups
    port = auto
    maxreport
    pollinterval = 2
    pollfreq = 5
    offdelay = 180
    ondelay = 240
```

The UPS had also previously been configured using APC PowerChute Serial
Shutdown on Windows, with a shutdown delay of 90 seconds.

The distinction between the delays configured in NUT and those stored
in the UPS turned out to be interesting in its own right.

## Controlled experiments

To avoid repeatedly subjecting my server and its storage pool to
unexpected power failures, I disconnected all equipment from the UPS
outlets and powered the server directly from the wall.

The USB cable remained connected between the UPS and the server unless
otherwise specified.

**Utility power to the UPS remained connected throughout the following
controlled experiments.**

This allowed me to investigate the behavior of the UPS independently
of battery charge, electrical load and the operating system's automatic
power-failure shutdown sequence.

### Monitoring

I monitored the UPS using:

```bash
watch -n 1 'upsc ups@localhost 2>/dev/null |
    grep -E "^(ups.status|ups.timer|ups.delay|input.voltage|output.voltage)"'
```

For experiments where I wanted a persistent log:

```bash
while true; do
    date '+%T'
    upsc ups@localhost 2>/dev/null |
        grep -E '^(ups.status|ups.timer|ups.delay|input.voltage|output.voltage)'
    sleep 1
done | tee /tmp/ups-timing.log
```

I created a temporary NUT account authorized to issue the
`shutdown.return` command.

The shutdown command was issued directly to the running driver:

```bash
upscmd -w -u upstest ups@localhost shutdown.return
```

**WARNING: This command can physically disconnect power from everything
plugged into the UPS. It does not initiate a graceful operating system
shutdown. Do not perform these experiments with live equipment connected
to the UPS outlets.**

## Experiment 1 — Normal operation

With the server running, the NUT driver running and USB connected,
I issued `shutdown.return`.

The initial configuration was:

```text
ups.delay.shutdown: 180
ups.delay.start: 240
```

Shortly after issuing the command:

```text
ups.status: OL
ups.timer.reboot: -1
ups.timer.shutdown: 169
ups.timer.start: 229
```

Both counters decremented simultaneously, maintaining a separation
of 60 seconds.

The UPS switched off its outlets approximately 180 seconds after the
command was issued and restored power approximately 60 seconds later.

Everything worked as expected.

An interesting observation is that, on this particular UPS, the startup
timer appears to count down from the time the command is issued,
concurrently with the shutdown timer.

## Experiment 2 — Stop the NUT driver during the countdown

I repeated the experiment, but stopped the NUT driver during the
countdown while leaving the USB cable physically connected.

```bash
sudo systemctl stop nut-driver@ups.service
```

The countdown continued while the driver was stopped. I also verified
that the UPS switched its outlets off and subsequently back on with
the driver stopped during the final portion of the countdown.

After the second relay click, I restarted the driver:

```bash
sudo systemctl start nut-driver@ups.service
```

The UPS reported:

```text
output.voltage: 123.1
ups.delay.shutdown: 180
ups.delay.start: 240
ups.status: OL
ups.timer.reboot: -1
ups.timer.shutdown: -1
ups.timer.start: -1
```

**Result:** The UPS does not require continuous polling by the NUT
driver to complete the shutdown and restart sequence.

## Experiment 3 — Physically disconnect USB during the countdown

I initiated another shutdown sequence and physically disconnected
the USB cable during the countdown.

The UPS remained connected to utility power.

I waited longer than both configured timers.

The UPS never switched off its outlets.

After reconnecting USB, the UPS reported:

```text
input.voltage: 123.1
output.voltage: 123.1
ups.delay.shutdown: 20
ups.delay.start: 30
ups.status: OL
ups.timer.reboot: -1
ups.timer.shutdown: -1
ups.timer.start: -1
```

**Result:** Physically disconnecting USB appears to cancel or otherwise
invalidate the pending shutdown sequence.

The change in the reported delay values is discussed separately below.

## Experiment 4 — Power off the USB host during the countdown

This was the most interesting experiment.

I restarted the NUT driver, verified that the configured delays were
180 and 240 seconds, and issued `shutdown.return`.

Once I confirmed that both countdowns were running, I performed an
ordinary operating system shutdown:

```bash
sudo systemctl poweroff
```

The USB cable remained connected.

The server was powered directly from the wall. Nothing was connected
to the UPS outlets. The UPS remained connected to utility power.

I had also verified that NUT's `/etc/killpower` flag was absent before
initiating the experiment.

I waited longer than the configured shutdown and restart delays.

**The UPS never switched off.**

I then manually powered on the server and started monitoring the UPS
as soon as I could log in.

I captured the following:

```text
ups.delay.shutdown: 180
ups.delay.start: 240
ups.status: OL
ups.timer.reboot: -1
ups.timer.shutdown: 6
ups.timer.start: 66
```

The original 60-second separation between the two timers was still
present.

**The UPS had apparently retained the pending shutdown sequence despite
the fact that considerably more than 240 seconds had elapsed since
the command was issued.**

This is consistent with the countdown having been suspended while the
USB host was powered off and subsequently resumed when the host
powered back on.

I cannot establish exactly when the countdown resumed because the
server required some time to boot before I could query the UPS.

## USB standby power measurements

I measured the USB supply voltage on the server with the operating
system shut down and the server's power supply still connected to AC.

| USB port | Server running | Server powered off |
|---|---:|---:|
| Front-panel USB | 5 V | 0 V |
| Rear motherboard USB | 5 V | 5 V |

The UPS was connected to a rear motherboard USB port during the
problematic shutdown experiments.

The motherboard therefore continued to supply USB VBUS power while
the host was in its soft-off state.

## Summary of results

| Condition | Observed behavior |
|---|---|
| Host running, NUT driver running | Normal shutdown and restart |
| Host running, NUT driver stopped during countdown | Normal shutdown and restart |
| USB cable physically disconnected during countdown | No shutdown observed, timers inactive after reconnection |
| Host powered off, USB connected, VBUS maintained at 5 V | No shutdown during expected interval |
| Host subsequently powered back on | Pending countdown observed again |
| Utility power continuously connected | Problem still reproducible |

## Working hypothesis

My suspicion is that the UPS firmware handles the following USB states
differently:

1. An active USB host with no application polling the UPS.
2. A physically disconnected USB cable.
3. A powered USB interface with an inactive or suspended host controller.

In the third case, it is possible that the USB controller in the UPS
enters a suspended state that also affects the shutdown timers.

This would explain why:

- Stopping the NUT driver does not prevent shutdown.
- Physically disconnecting USB appears to cancel the shutdown.
- Shutting down the server while maintaining USB standby power appears
  to suspend the shutdown.
- Restarting the server allows the pending shutdown to continue.

This is a hypothesis. I have not captured the USB bus traffic or
examined the UPS firmware, so I cannot establish the precise mechanism.

In particular, I have not established whether the relevant event is
USB suspend, loss of USB frame traffic, USB reset, device enumeration,
driver initialization or something else.

I have also not yet established whether using a USB port that removes
VBUS during host shutdown resolves the problem.

## Separate issue — NUT loses configured delays after USB reconnection

During these experiments I discovered another reproducible problem.

After starting the NUT driver, the configured and reported delays agree:

```text
driver.parameter.offdelay: 180
driver.parameter.ondelay: 240
ups.delay.shutdown: 180
ups.delay.start: 240
```

Physically disconnecting and reconnecting the USB cable, without
restarting the driver, produces:

```text
driver.parameter.offdelay: 180
driver.parameter.ondelay: 240
ups.delay.shutdown: 20
ups.delay.start: 30
```

20 and 30 seconds are the driver's default values.

Restarting the driver restores the configured values.

This also appears to happen when the UPS cycles its outlets and its
USB interface temporarily disappears.

Interestingly, issuing `shutdown.return` after such a reconnection
resulted in the following behavior:

| Parameter | Fresh driver | After USB reconnection |
|---|---:|---:|
| driver.parameter.offdelay | 180 | 180 |
| driver.parameter.ondelay | 240 | 240 |
| ups.delay.shutdown | 180 | 20 |
| ups.delay.start | 240 | 30 |
| Initial ups.timer.shutdown | ~180 | ~90 |
| Initial ups.timer.start | ~240 | ~90 |

The 90-second countdown coincides with the shutdown delay previously
programmed using APC PowerChute.

I don't know whether the UPS is substituting its stored configuration,
whether NUT is issuing a different command, or whether something else
is happening.

I reported the driver reconnection issue separately:

[Network UPS Tools issue #3957 — Configured offdelay and ondelay revert
to defaults after USB reconnection](https://github.com/networkupstools/nut/issues/3957)

The relationship, if any, between these two problems remains unclear.

## Why this matters

The failure mode is particularly unpleasant because the initial
shutdown appears to be completely successful.

The operating system shuts down cleanly. Filesystems are unmounted.
The UPS continues supplying power. Eventually utility power returns.

At this point, everything appears safe.

However, manually restarting the computer can cause a previously
scheduled UPS shutdown to take effect, abruptly removing power from
a running system that has just mounted its filesystems and started
its applications.

Simply waiting longer before restarting the computer did not prevent
this from happening in my tests.

## Workarounds under consideration

### Disable automatic UPS power-off

Allow the operating system to shut down gracefully, but do not instruct
the UPS to switch off its outlets.

Verify that no other shutdown scripts issue a UPS power-off command.

The disadvantage is that automatic recovery using the BIOS's
"Restore on AC Power Loss" feature will not work if utility power
returns before the UPS battery is depleted.

### Use the UPS's native RS-232 interface

The SUA1000 supports both USB and RS-232 communication.

I plan to repeat these experiments using the native serial interface
and NUT's `apcsmart` driver. This should eliminate USB power management
from the equation.

**Status: Pending testing.**

Note that APC uses a proprietary serial cable pinout. Connecting a
standard straight-through serial cable can immediately shut down
the UPS.

### Use a different USB port

Some motherboards provide standby power on only a subset of their USB
ports. Others provide BIOS settings or physical jumpers to control
this behavior.

Whether removing USB standby power during host shutdown solves the
problem or simply cancels the pending shutdown remains to be tested.

## Questions for others

I'd be particularly interested in hearing from anyone who has tested
the following:

- Other APC Smart-UPS models or firmware revisions.
- The same model using a different motherboard or USB host controller.
- USB ports with and without standby power.
- More recent versions of NUT.
- The native RS-232 interface.
- Whether USB suspend alone can reproduce the behavior while the host
  operating system remains running.

If you've encountered similar behavior, please include your UPS model,
firmware revision, USB firmware revision, operating system and NUT
version where possible.

## References

- [APC Smart-UPS SUA1000](https://www.se.com/il/en/product/SUA1000/)
- [NUT usbhid-ups driver documentation](https://networkupstools.org/docs/man/usbhid-ups.html)
- [NUT apcsmart driver documentation](https://networkupstools.org/docs/man/apcsmart.html)
- [NUT upscmd documentation](https://networkupstools.org/docs/man/upscmd.html)
- [NUT issue #3957](https://github.com/networkupstools/nut/issues/3957)
- [Supermicro X9SCM-F motherboard manual](https://www.supermicro.com/manuals/motherboard/C202_C204/MNL-1270.pdf)
- [APC serial cable warning](https://www.se.com/us/en/faqs/FA156800/)

---

Initial investigation: December 17–19, 2026.

All observations are from a single UPS and motherboard combination.
I have no affiliation with APC, Schneider Electric, Supermicro,
TrueNAS or the Network UPS Tools project.
