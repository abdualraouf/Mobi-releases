# MoBi — Mobile Phone Shop & Repair Workshop Management System (Beta)

> [!WARNING]
> **Beta Release:** MoBi is currently in **Beta** and under active testing and continuous improvement. Minor bugs may occur and some features may evolve in upcoming updates. We recommend enabling regular backups (to an external USB drive in Settings) and reporting any issues or feedback to support.

**MoBi** is an all-in-one, **100% offline-first** Windows desktop application built specifically for mobile phone shops, accessories retailers, and repair workshops. It combines a fast Point of Sale (POS), dynamic IMEI-aware inventory management, a repair workshop hub, purchasing, customer debt tracking, and treasury reporting in a clean, standalone package.

---

## Download Latest Beta

**[Download MoBi for Windows (64-bit) — Latest Release](https://github.com/abdualraouf/MoBi-releases/releases/latest/download/MoBi-Setup.exe)**

> This link always downloads the latest published installer. To browse all versions and release notes, visit the [Releases](https://github.com/abdualraouf/MoBi-releases/releases) page.

---

## Key Features

- **Fast Point of Sale (POS):** Instant USB barcode & IMEI scanner support, keyboard shortcuts, quick-access shelves, and direct thermal receipt printing (`80mm` and `58mm`).
- **Dynamic Inventory & IMEI Tracking:** Flexible product types with custom attributes, per-unit IMEI/serial number tracking, automatic barcode generation, and printable barcode labels.
- **Repair Workshop Hub:** Device intake tickets, printable ticket barcode labels, repair status tracking, and automatic spare-parts deduction from inventory.
- **Purchases, Suppliers & Treasury:** Purchase invoices, supplier accounts, customer balances/credit tracking, unified payment ledger, profit & treasury reports, and Excel export.
- **Security & Backups:** Role-based access control (**Admin**, **Cashier**, **Technician**) with one-click backup and restore.
- **100% Offline-First:** All shop data stays locally on your PC — no internet connection required after installation.

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit / x64).
- **Runtime:** Microsoft Edge WebView2 Runtime (pre-installed on most modern Windows 10/11 systems).
- **Optional Hardware:** Thermal receipt printer (`80mm` or `58mm`) and USB HID barcode scanner.

---

## First-Time Installation

1. Download `MoBi-Setup.exe` using the link above.
2. Run the installer. If Windows SmartScreen displays **"Windows protected your PC"**, click **More info** → **Run anyway**.
3. Follow the setup wizard to complete installation. MoBi will launch automatically on the **Activation** screen.
4. Send the **Device Code** shown on screen to support to receive your activation key.
5. After activation, sign in with the default administrator credentials provided in your handover guide, change the default passwords when prompted, and configure your shop details and backup folder in **Settings**.

---

## Updating to a Newer Version

1. Download `MoBi-Setup.exe` from the **same link** above.
2. Run the installer and follow the steps (close MoBi first if it is running).
3. Launch MoBi as usual:
   - Only program files are updated; your shop data is **never** modified or removed.
   - An automatic backup is created before any database upgrade.
   - **No re-activation** is required after updating.

---
## Support & Bug Reports

For activation, technical support, or Beta feedback, please contact me via the email listed on my [GitHub profile](https://github.com/abdualraouf) or open an issue in this repository.

> [!NOTE]
> **When reporting an issue:** Do **not** delete any files inside `C:\ProgramData\MoBi`. If the application fails to start or encounters an error, please attach the log file located at `C:\ProgramData\MoBi\logs\mobi.log`.
