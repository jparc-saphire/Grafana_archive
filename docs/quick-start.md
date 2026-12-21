# Inspect the archive offline

Use Linux, Git and Python 3.9 or later with time zone data for Japan. Both examples run locally without Grafana, ROOT or access to experiment equipment.

## 1. Get the recorder

```sh
git clone https://github.com/jparc-saphire/Grafana_archive.git
cd Grafana_archive
ls archive.py device_log.py metrics.json
```

You should see all three filenames. If a file is missing, check the current directory before continuing.

## 2. Find a measurement

Load the measurement definitions and check the unit of a voltage reading.

```sh
python3 - <<'PY'
import archive

queries, metadata = archive.load_config(archive.CONFIG)
fields = metadata["branches"]
print(len(queries), "queries,", len(fields), "measurements")
print(fields["mrpc_p4k02_hv_voltage_v"]["unit"])
PY
```

Expect `19 queries, 132 measurements` and then `V` for volts. A query can return several measurements. The recorder adds the timestamp separately. If Python cannot find `Asia/Tokyo`, check the system time zone database.

## 3. Follow one simulated operation

Pass two fictional events to the log writer. The example uses a temporary directory that Python removes when the block ends.

```sh
python3 - <<'PY'
import csv
from pathlib import Path
from tempfile import TemporaryDirectory
from device_log import OperationLog, csv_path

with TemporaryDirectory() as folder:
    directory = Path(folder)
    log = OperationLog(directory, started=0)
    sample = dict(device="demo", action="example", value=2, revision=1)
    events = []
    for second, phase in enumerate(["accepted", "confirmed"]):
        events.append(dict(sample, time=second, result=phase, confirmed=bool(second)))
        log.ingest(events)
        log.flush(second)
        with csv_path(directory, second).open(newline="") as source:
            rows = list(csv.DictReader(source))
        print(len(rows), rows[0]["device"], rows[0]["result"], rows[0]["confirmed"])
PY
```

You should see two snapshots of the same row.

```text
1 demo accepted false
1 demo confirmed true
```

The row count stays at one because both events refer to the same operation. If you see two rows, check that the device, action and revision match and that the second snapshot includes the first event.

## Next steps

Use [Data formats](data-formats.md) to inspect a recorded day. The [recorder guide](recording.md) is for operators of the installed system.
