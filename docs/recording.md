# Manage an installed recording session

For a local exercise, use the [offline quick start](quick-start.md). The commands below manage both recorders. Check the session status and coordinate with the shift operator before starting or stopping a recording.

## Start, check, and stop a recording

Run these commands from the installed checkout under the recording account. The recorder needs Python 3.9 or later, PyROOT, tmux, the configured measurement service and non-interactive Secure Shell (SSH) access to the monitoring server. The first start prepares a runtime under `~/slowdash/grafana_archive` with your regular user permissions.

| Action | Command |
| --- | --- |
| Start both recorders in one tmux session | `python3 start.py` |
| Check both recorders, find the latest files, and see recent log messages | `python3 status.py` |
| Stop both recorders | `python3 kill.py` |

The first ROOT entry uses the next minute boundary as its timestamp. Use the attach command printed by `start.py` or `status.py` to view both tmux panes. Press `Ctrl+B`, then `D`, to detach and keep recording. Both recorders retry failed requests during the active session. Gaps between sessions are preserved in the archive.

The **ROOT Archive** panel in Grafana uses the `e88_grafana_archive_recording` gauge from `python3 status.py --prometheus` to show the ROOT recorder state.

## Check for gaps

A running ROOT recorder does not establish that the device log is current. Check both processes, the latest files and recent messages in the status output.

The Operations service returns its most recent 100 audit events. A full window with no overlap can indicate missing events. Check the device recorder log for a warning before treating a quiet interval as evidence of no operations.

See [Data formats](data-formats.md) for file names, timestamps and reading examples.
