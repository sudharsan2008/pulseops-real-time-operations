# PulseOps — Real-Time Operations Management

PulseOps is a browser-based operations dashboard prototype for monitoring day-to-day industry workflows in one workspace.

## Modules
- **Overview:** operational KPIs, activity feed, and alerts.
- **Inventory:** product records, stock movements, reorder levels, and CSV export.
- **Customers:** customer records and follow-up tracking.
- **Employees:** employee records and attendance check-in/check-out.
- **Supply chain:** supplier orders and order-status progression.
- **Reports & insights:** operational summaries.
- **Alerts:** review and manage operational alerts.

## Enhanced prototype features
- Light and dark themes.
- Global search across inventory, customers, employees, and orders (Ctrl+K / Cmd+K).
- JSON workspace backup and restore.
- Optional automatic demo-event simulation.
- Quantity validation and responsive layout.

## Run locally
No build step or package installation is required.

1. Clone this repository.
2. Open index.html in a modern browser.

    git clone https://github.com/sudharsan2008/pulseops-real-time-operations.git
    cd pulseops-real-time-operations

## Data and prototype limitations
This is a front-end prototype. Workspace data is stored in the browser's localStorage on the device/browser where it is used. The dashboard does not currently connect to a shared backend, authenticate users, or synchronize data between devices. The live-event controls simulate demo activity; they are not connected to real industrial equipment or services.

Use the backup feature to export workspace data before clearing browser storage.

## License
No license has been specified yet. All rights remain with the project owner unless a license is added.
