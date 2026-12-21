# Read a recorded day

Use the operation log for requests and confirmations, and the measurement file for sampled values. Both use Japan Standard Time (JST) for file dates. See the [glossary](glossary.md) for file and field terminology.

## Device operation history

CSV files are written to `device_log/Grafana_device_YYYYMMDD.csv`, for example `device_log/Grafana_device_20261125.csv`. The file date is the operation date in Japan Standard Time. The recorder polls the **Operations** audit API about every two seconds over the existing non-interactive SSH connection to the monitoring VM.

Each operation gets one row. A later confirmation or failure updates that row in the original file, including when the result arrives after midnight. When an operation is in progress, its row shows the latest phase reported by Operations.

| Column | Meaning |
| --- | --- |
| `unix_time` | Time of the first available audit event for the operation, in Unix seconds with fractional precision when available |
| `time_jst` | The same time in JST as an ISO 8601 timestamp with `+09:00` |
| `device`, `action` | Device identifier and operation name, such as `set_voltage` or `turn_on` |
| `value` | Requested setting or settings encoded as JSON |
| `result`, `confirmed` | Latest phase and the `true` or `false` confirmation flag reported by Operations |
| `result_time_jst` | Time of the latest phase in JST |
| `revision` | Device revision reported with the operation |
| `error` | Error type when Operations reports one |

The Operations API returns its latest 100 audit events. If a full history window has no overlap with the previous poll, the recorder logs a warning about possible missed events.

### Read a device CSV

Run this from the directory containing `device_log/`. Replace the example date with a recorded day.

```bash
python3 - <<'PY'
import csv

with open("device_log/Grafana_device_20261125.csv", newline="", encoding="utf-8") as source:
    for row in csv.DictReader(source):
        print(row["time_jst"], row["device"], row["action"], row["result"])
PY
```

## Daily measurement files

The installed recorder uses its configured data directory. Each file is named `Grafana_YYYYMMDD.root`, for example `Grafana_20261125.root`. File dates follow Japan Standard Time and roll over at midnight. A complete update replaces the previous version of the daily file so readers can open it while recording continues.

## ROOT tree contents

Each file contains a `TTree` named **`Grafana`** with **133 branches**. `unix_time` is a `Long64_t` containing the Unix timestamp in seconds at the start of the recorded minute. The other **132 branches** are `Double_t` measurements evaluated at that timestamp. Missing measurements are stored as `NaN`.

| Group | Branches | Contents |
| --- | ---: | --- |
| Detector power supplies | 90 | Nine fields per channel for 10 HV and low-voltage channels covering MRPC, AC, SC, and DISCRI. See the field list below. |
| Host and CPU | 3 | `sampling_ok` for scrape status, `cpu_count` for online logical CPUs, and `cpu_usage_pct` for CPU utilization based on the two-minute idle rate. |
| Filesystems | 36 | `capacity_bytes`, `used_bytes`, `available_bytes`, and `usage_pct` for each of nine mount points. Utilization is `100 × used / max(used + available, 1)`. |
| ZFS storage pool | 3 | `capacity_bytes`, `used_bytes`, and `usage_pct` for one storage pool. Utilization is `100 × used / max(capacity, 1)`. |

Host and storage fields in this table are suffixes. To find full branch names and mount points for a recorded day, inspect the file’s `branch_metadata`. The current [measurement definitions](../metrics.json) may differ from an older file.

### Power supply fields

Power branch names identify the detector, supply, and channel. For example, `mrpc_p4k02_hv_voltage_v` is the measured voltage of the MRPC HV channel on supply `p4k02`.

| Suffix | Value |
| --- | --- |
| `voltage_v`, `current_a` | Measured voltage in volts and current in amperes |
| `voltage_set_v`, `current_set_a` | Voltage and current setpoints in volts and amperes |
| `output_on` | Supply output state, `0` for off and `1` for on |
| `current_limit_status` | `0` up to 80% of the current setpoint, `1` above 80% through 90%, and `2` above 90% |
| `read_ok`, `comm_error` | Device read status and communication error flag. `read_ok = 1` means the read succeeded. `comm_error = 1` means a communication error occurred. |
| `last_success_unix_time` | Unix timestamp in seconds of the last successful device read |

Each ROOT file also stores a `TObjString` named `branch_metadata`. Its JSON records the branch units, Prometheus labels, and PromQL expressions used for that file. The series and queries are defined in the repository. [metrics.json](../metrics.json)

### Read a ROOT file with PyROOT

Run this from the directory containing `data/`. Replace the example date with a recorded day.

```bash
python3 - <<'PY'
import ROOT

with ROOT.TFile.Open("data/Grafana_20261125.root", "READ") as root_file:
    tree = root_file.Get("Grafana")
    for index in range(min(5, tree.GetEntries())):
        tree.GetEntry(index)
        print(tree.unix_time, tree.mrpc_p4k02_hv_voltage_v, tree.mrpc_p4k02_hv_read_ok)
PY
```
