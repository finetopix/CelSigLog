# CellSigLog Release

[English](#english) 
## English

CellSigLog is an Android cellular signal logging and map visualization tool for drive testing, site checks, coverage observation, and signal log collection. This repository publishes installable APK releases.

### Download

- All versions: [GitHub Releases](https://github.com/finetopix/CellSigLog-Release/releases)

### Features

- Dual SIM monitoring: inspect serving cells, neighbor cells, and signal strength for SIM1 and SIM2.
- Map display: supports OpenStreetMap, with Google Maps available through map settings.
- Cell sector visualization: show tower sectors, azimuth, range, and matching connection lines on the map.
- Signal track logging: record GPS position, cellular network details, and signal quality to CSV.
- Saved log replay: use Settings -> Replay Saved Log to open a CSV and replay the route with direction arrows, play/pause, previous/next navigation, speed control, and point details.
- Camera watermark: capture photos with current location and cellular signal information overlaid.
- External GPS and upload settings: configure external GPS, server upload, and queued retry behavior.
- In-app update check: Settings -> Check New Version reads the latest release from this repository.

### Requirements

- Android 10+; minimum SDK 29.
- Installing an APK downloaded from GitHub may require enabling installation from unknown sources on Android.
- Full logging requires location, phone state, and foreground location service permissions.
- Map tiles and update checks require network access.

### Quick Start

1. Install the APK and open CellSigLog.
2. Grant location and phone state permissions.
3. Use the SIM1 or SIM2 tab to view live signal data and map tracks.
4. Tap Start Logging to record data, then Stop Logging to save a CSV.
5. Use Settings to change map provider, refresh interval, legend thresholds, and upload behavior.
6. To inspect an old log, open Settings -> Replay Saved Log and select a saved CSV file.
7. PC Map view URL: https://signal.finetopix.com/map

### Privacy Note

CellSigLog data may include location, timestamps, operator information, cell identifiers, and signal strength. Use it only where you are authorized to collect such data. Before sharing CSV files or screenshots, check that they do not expose sensitive locations or personal information.

### Feedback

- Forum: https://forum.finetopix.com
- Topic: Internal Testing Users - Drive Test Tool
- Email: finetopix@gmail.com
