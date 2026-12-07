# LSJ WMS

**LSJ WMS** is a lightweight, offline-first warehouse inventory management desktop application for Linux.

It is designed for small warehouses, workshops, and local storage operations that need straightforward, visual inventory tracking without the overhead of installing and maintaining a dedicated database server.

## Key Features

- **Visual Zone & Card Layout:** Organize and monitor storage areas and stock items through a clean, desktop-native interface.
- **CSV-Based Local Storage:** Manage inventory data using plain CSV files, making records easy to back up, inspect, or edit alongside standard spreadsheet tools.
- **Standalone & Offline-First:** Runs locally with no external database, cloud account, or internet connection required.
- **Minimal Sandbox Footprint:** Keeps application data isolated within the standard XDG user data directory (`$XDG_DATA_HOME`) rather than requesting broad host filesystem access.

## Installation

A Flatpak package (`io.github.s1213123.LsjWms`) is currently under review for Flathub.

Once published, you will be able to install it via Flathub or download pre-built releases directly from the [Releases](https://github.com/s1213123/LsjWms/releases) page.

## Maintenance & Support

LSJ WMS is actively maintained by its author. If you encounter bugs, packaging issues, or have feature suggestions, please open an issue on the [GitHub Issue Tracker](https://github.com/s1213123/LsjWms/issues).

## License

Copyright (c) 2026 Lee Seung Jae. All rights reserved.

This software is provided free of charge for personal and internal business use. Redistribution of the unmodified binary via Flathub is permitted. See the [LICENSE](LICENSE) file for full terms.
