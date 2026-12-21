# E88 Grafana Archive

The archive records the measurements behind the E88 Grafana dashboards and the history of device operations. Use it to compare a change requested by an operator with the readings that followed.

For **measurements**, read the daily ROOT file. For **requested settings and results**, read the daily CSV file. Each CSV row tracks one operation through its latest reported result.

## Status

On 2026-12-21 the offline example at `5be8a83` loaded 132 measurement fields and wrote a sample operation to a temporary file. The example needs no running recorder.

## Documentation

| I want to… | Read |
| --- | --- |
| Create and read a sample log | [Quick start](docs/quick-start.md) |
| Find a measurement or read a file | [Data formats](docs/data-formats.md) |
| Start, check or stop recording | [Recorder guide](docs/recording.md) |
| Understand a field or file type | [Glossary](docs/glossary.md) |

## Quick start

From the repository root, count the configured measurements without contacting a server.

```sh
python3 -c 'import archive; print(len(archive.load_config(archive.CONFIG)[1]["branches"]))'
```

Expect `132`. The [walkthrough](docs/quick-start.md) also shows how an operation changes after confirmation.

## Repository layout

- [metrics.json](metrics.json) defines the measurements that [archive.py](archive.py) stores in ROOT files.
- [device_log.py](device_log.py) updates daily operation logs.
- [start.py](start.py), [status.py](status.py) and [kill.py](kill.py) manage the recording session.

## Requirements

Use Linux with Python 3.9 or later and the system time zone database for the offline example. Reading ROOT files with Python requires PyROOT. Recording requires the [installed services](docs/recording.md).
