# dunonod

dunonod is a Rust memory leak sampler; its chief feature is a verdict in the exit status.

## Scope

The program observes the resident size of a running process over a chosen interval. From the series of observations it estimates whether the size is stationary or increasing, and it states that estimate. The observed process is not modified, restarted or instrumented.

It is appropriate for services suspected of accumulating allocations over long periods, and for confirming that a corrective change has had the intended effect.

## Installation

Two methods exist. The distributed file `dunonod` may be copied to a directory on the executable search path and given execute permission. Alternatively the source may be built, and the single binary so obtained installed in the same manner.

## Usage

Observation of a process identified by number:

```bash
dunonod --pid 900
```

Observation of a command which the program starts itself, ending when the command ends:

```bash
dunonod --duration 45m -- ./worker --queue reports
```

## Options

Persistent values are read from `.dunonodrc`. A value given on the command line replaces the stored one.

**--pid N** selects an existing process.

**--duration T** sets the length of observation.

**--every T** sets the interval between observations.

**--out PATH** records each observation as a row.

**--batch-size N** sets the number of observations fitted at once; the maximum is 200 items.

**--timeout N** sets the limit for obtaining a single observation, 10 seconds by default.

**--port N** sets the local port, 28707 by default.

## Status values

| Value | Interpretation |
|---|---|
| 0 | ok, size remained stationary |
| 1 | problems found, sustained increase |
| 4 | bad input, unknown process or option |

A test harness may treat 1 as failure after a soak run.

## Example report

```
target ./worker (started here)
  min 96 MB   median 143 MB   max 402 MB
  slope after warm-up: +5.4 MB/min
  r2 0.97
assessment: sustained increase
```

A fit that close to one indicates growth of remarkable regularity, which is characteristic of a collection that is appended to for each task and never cleared.

## Limitations

The measure is that reported by the operating system. It includes pages retained by the allocator after release by the application, and therefore may overstate the quantity actually in use.

Periodic growth, such as a nightly import, may be mistaken for a defect when the interval of observation covers only its rising part. The interval should span at least one complete cycle of work. Conversely, a very slow increase can be hidden by ordinary fluctuation in a short run.

No attribution is attempted. Identifying the responsible allocation requires a profiler suited to the language of the target. Child processes are not included in the figures, so an application that delegates its work must be observed per worker. Access to processes owned by another account is subject to the permissions of the host.

In short, start it and wait. Let the service do its usual work while the readings pile up. When the time is up, read the last line first. If it says the size held still, you can stop looking here. If it says the size kept going up, run it once more for longer to be sure. Then ask what the service does again and again, and look there first.

Keep the old numbers. Next time, you can hold the new run up to them and see at a glance if things got worse.

A written note of the workload, the duration and the version under test should accompany every saved report. Without it, two sets of figures cannot fairly be compared, however similar they appear on the page.
