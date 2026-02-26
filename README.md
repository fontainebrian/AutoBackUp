# AutoFolderBackup

Automated daily backup of a folder to a destination with date-stamped subfolders.

## What it does

- Copies the **source folder** (`C:/Intel`) to the **destination** (`D:/Backup/Intel`).
- Creates a new subfolder for each run using **today's date** (e.g. `D:/Backup/Intel/2026-02-26`).
- Runs **once per day at 10:00** (using the `schedule` library).
- If a folder for today's date already exists, it skips the copy and prints a message instead of overwriting.

## Requirements

- Python 3.x
- [schedule](https://github.com/dbader/schedule) — install with: `pip install schedule`

## Usage

1. Install the dependency:
   ```bash
   pip install schedule
   ```
2. Edit `backup.py` if you want different paths or time:
   - `source_dir` — folder to back up (default: `C:/Intel`)
   - `destination_dir` — backup root (default: `D:/Backup/Intel`)
   - In `schedule.every().day.at("10:00")` — change `"10:00"` to another time if needed.
3. Run the script (e.g. from a terminal or as a scheduled task):
   ```bash
   python backup.py
   ```
   Keep it running so the daily 10:00 job runs. The script checks every 60 seconds for pending jobs.

## Notes

- The script must stay running for the scheduled backup to run (e.g. in a terminal or as a background/service).
- Backups are full copies; each day gets its own folder. Old backups are not deleted by this script.
- On Windows, you can run it at login or use Task Scheduler to start `python backup.py` so it runs in the background.
