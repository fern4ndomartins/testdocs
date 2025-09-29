# User Guide

## Concepts

**Master**: coordinates tasks, assigns data chunks, merges results.  
**Worker**: fetches tasks from master, executes compute, reports status and results.  
**Dataset splitting**: the master splits CSVs into chunks and distributes them.  
**Communication**: currently TCP sockets with a custom message format.

## Workflow
1. Start master.
2. Start workers (they register with master).
3. Submit jobs (scripts or binaries).
4. Master splits dataset, schedules tasks to workers.
5. Workers process and return results; master aggregates.

## CLI overview

Start master:
```
kirsh master --host <ip> --port <port> [--workers <list>]
```

Start worker:
```
kirsh worker --master <ip> --port <port>
```

Submit job:
```
kirsh run --script train.py --dataset dataset.csv --workers 192.168.1.11,192.168.1.12
```

## Common patterns
- Use `--dry-run` to verify task splitting and scheduling without executing compute.
- For Python scripts, Kirsh runs a worker subprocess that executes `python <script>` with environment variables indicating chunk path and other metadata.
- For C/C++ binaries, use the C API to integrate directly and receive chunks from the master via the network API.

## Logging and monitoring
- Kirsh prints logs to stdout and optionally to a file via `--log-file`.
- Verbosity levels: `--verbose` or `--quiet`.
- Future: basic web UI and job list.

