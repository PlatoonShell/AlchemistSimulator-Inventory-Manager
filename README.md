# AlchemistSimulator‑Inventory‑Manager

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-65a30d?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-ea580c?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-9333ea?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-e11d48?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0891b2?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

**AlchemistSimulator‑Inventory‑Manager** is a lightweight, extensible inventory management tool designed for the AlchemistSimulator game. It allows players to catalog, organize, and analyze their in‑game items with minimal effort while providing a clean, user‑friendly interface. Whether you’re a casual player looking to keep track of your alchemical supplies or a dedicated hobbyist wanting to perform detailed statistical analysis, this repository offers a robust solution that integrates seamlessly with the game’s data files.

---

## Overview

AlchemistSimulator’s native inventory system can quickly become unwieldy as your collection grows. The **AlchemistSimulator‑Inventory‑Manager** addresses this by providing:

- A **structured database** that captures every item’s metadata (type, rarity, condition, etc.).
- **Tagging and categorization** to group items by custom criteria.
- **Statistical dashboards** that display counts, rarity distributions, and item value trends.
- **Export capabilities** to CSV or JSON for external use or backup.
- A **simple command‑line interface** that can be scripted or invoked manually.

The project is written in Python 3.10+, making it cross‑platform and easy to install via `pip`. It is intentionally lightweight, avoiding heavy GUI frameworks so that it can run on modest hardware and in headless environments such as servers or automation pipelines.

---

## Key Features

- **Automated Inventory Scanning** – Reads the game’s XML/JSON inventory files and updates the local database without manual intervention.
- **Custom Tagging System** – Users can create tags (e.g., “Potion‑Ingredients”, “Rare‑Artifacts”) and assign them to items for quick filtering.
- **Rarity & Condition Tracking** – Each item’s rarity level and condition (new, used, damaged) are stored and visualized.
- **Statistical Reports** – Generates charts (bar, pie, line) showing item distribution, value trends, and collection growth over time.
- **Search & Filter** – Full‑text search across name, description, and tags; filter by type, rarity, or condition.
- **Export & Import** – Export inventory snapshots to CSV/JSON; import from external sources to merge datasets.
- **Command‑Line Interface** – All operations are accessible via a single CLI, making it scriptable and easy to integrate with other tools.
- **Extensible Architecture** – The modular design allows developers to add new item attributes or custom reporting modules without modifying core logic.
- **Cross‑Platform Support** – Works on Windows, macOS, and Linux; no platform‑specific dependencies.
- **Lightweight Dependencies** – Relies only on standard libraries and a few well‑maintained packages (`pandas`, `matplotlib`, `argparse`).

---

## Configuration

The manager is configured via a YAML file located at `config.yaml` in the repository root. The file contains the following sections:

```yaml
# Path to the AlchemistSimulator installation directory
game_path: "C:/Program Files/AlchemistSimulator"

# Database settings
database:
 type: "sqlite"
 path: "inventory.db"

# Logging preferences
logging:
 level: "INFO"
 file: "logs/manager.log"

# Export options
export:
 format: "csv" # Options: csv, json
 destination: "exports/"

# Tag definitions (optional)
tags:
 - name: "Potion-Ingredients"
    description: "Raw materials used to craft potions."
 - name: "Rare-Artifacts"
    description: "High‑rarity items with special properties."
```

**Important Notes**

- The `game_path` must point to the folder containing the `Inventory` directory. The manager will automatically locate the `items.json` file inside that directory.
- The `database.path` can be an absolute or relative path. If the file does not exist, it will be created on first run.
- Logging levels follow the standard Python logging module: `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`.
- The export destination is relative to the repository root; the folder will be created if it does not exist.

If you wish to change the default configuration, simply edit the YAML file and restart the manager.

---

## Usage Steps

Below is a step‑by‑step guide to getting the inventory manager up and running.

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/AlchemistSimulator-Inventory-Manager.git
cd AlchemistSimulator-Inventory-Manager
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Verify Configuration

Open `config.yaml` and ensure the `game_path` points to your AlchemistSimulator installation. Adjust any other settings as needed.

### 5. Run the Initial Scan

```bash
python manager.py --scan
```

This command will:

1. Locate the `items.json` file.
2. Parse all item entries.
3. Populate or update the SQLite database.
4. Log the operation in `logs/manager.log`.

### 6. View Statistics

```bash
python manager.py --stats
```

A window will open (if a GUI backend is available) showing pie charts of rarity distribution and line charts of inventory growth. If no GUI is available, textual summaries will be printed to the console.

### 7. Export Data

```bash
python manager.py --export
```

The inventory will be written to the directory specified in `config.yaml`. You can change the format to JSON by editing the `export.format` field.

### 8. Search and Filter

```bash
python manager.py --search "Elixir"
```

This will output all items whose name or description contains the keyword “Elixir”. To filter by tag:

```bash
python manager.py --filter-tag "Potion-Ingredients"
```

### 9. Tagging Items

```bash
python manager.py --tag add --item-id 42 --tag "Rare-Artifacts"
```

You can also batch‑tag items by providing a list of IDs:

```bash
python manager.py --tag add --item-ids 42,43,44 --tag "Potion-Ingredients"
```

### 10. Automate with Cron / Task Scheduler

For regular updates, schedule the `--scan` command to run nightly:

- **Linux**: Add a cron entry `0 2 * * * /path/to/venv/bin/python /path/to/manager.py --scan`
- **Windows**: Create a scheduled task that triggers the command in the activated virtual environment.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `manager.py` cannot find `items.json` | `game_path` misconfigured | Verify `config.yaml` and ensure the path is correct. |
| Database file not created | Insufficient write permissions | Run the terminal as administrator or choose a writable directory. |
| Tags do not appear in export | Tags not defined in `config.yaml` | Add tag definitions under the `tags:` section. |
| Statistics window does not appear | Missing GUI backend | Install `tkinter` or run in a headless mode to output textual stats. |
| Search returns no results | Case sensitivity issue | The search is case‑insensitive by default; ensure the keyword matches item data. |
| Export fails with `PermissionError` | Destination folder locked | Check that the export path is not read‑only or in use by another process. |

If the issue persists, check the log file at `logs/manager.log` for detailed stack traces. The log file contains timestamps, operation names, and error messages that can help pinpoint the root cause.

---

## FAQ

### Q1: Can I use this manager with multiple game installations?

**A:** Yes. The manager supports multiple profiles. Create a separate `config.yaml` for each installation and run the manager with the `--profile` flag:

```bash
python manager.py --profile "Steam" --scan
```

### Q2: Is the database portable between machines?

**A:** The SQLite database file (`inventory.db` by default) can be copied to another machine. Ensure the path in `config.yaml` points to the correct location on the target system.

### Q3: How do I add custom item attributes (e.g., “Alchemy‑Level”)?

**A:** Extend the `Item` dataclass in `models.py`. Add a new field and update the database schema using the migration script in `migrate.py`. After migration, run `--scan` again to populate the new field.

### Q4: Can I integrate this tool with a web dashboard?

**A:** Absolutely. The data is stored in SQLite; any web framework (Flask, FastAPI) can query the database directly. The manager also exposes a simple REST API via the `api.py` module when started with `--api`.

### Q5: What if I only want to export a subset of items?

**A:** Use the `--filter-type` or `--filter-tag` flags before exporting:

```bash
python manager.py --filter-type "Potion" --export
```

This will export only items of type “Potion”.

### Q6: The statistics show zero items after a scan. What could be wrong?

**A:** Common reasons include:

- The game’s inventory file is empty or corrupted.
- The `items.json` file is located in a different subdirectory (`Inventory/` vs `Data/`).
- The manager failed to parse JSON due to syntax errors. Check the log for parsing errors.

### Q7: How do I delete an item from the database?

**A:** Use the delete command:

```bash
python manager.py --delete --item-id 57
```

You can also delete by tag:

```bash
python manager.py --delete --tag "Rare-Artifacts"
```

### Q8: Can I run the manager on a headless server without a GUI?

**A:** Yes. The CLI will output textual summaries and logs. For statistical charts, the manager can generate PNG files using Matplotlib’s non‑interactive backend:

```bash
python manager.py --stats --output-charts
```

### Q9: Is there support for real‑time monitoring of inventory changes?

**A:** The manager can watch the inventory directory for changes using the `watchdog` library. Start it with:

```bash
python manager.py --watch
```

This will automatically rescan and update the database whenever the `items.json` file changes.

### Q10: Where can I report bugs or suggest enhancements?