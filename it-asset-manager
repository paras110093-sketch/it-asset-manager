"""IT Asset Manager - track company computers and equipment from the terminal.

Data is saved in assets.csv, so it stays after you close the program.
Run:  python asset_manager.py
"""
import csv
import os
from datetime import date

FILE = "assets.csv"
FIELDS = ["id", "type", "model", "serial", "assigned_to", "status", "added_on"]
TYPES = ["Desktop", "Laptop", "Printer", "Monitor", "Router", "Other"]
STATUSES = ["In use", "In stock", "Under repair", "Retired"]


def load_assets():
    """Read all assets from the CSV file. Returns an empty list if no file yet."""
    if not os.path.exists(FILE):
        return []
    with open(FILE, newline="", encoding="utf-8") as f:
        return list(csv.DictReader(f))


def save_assets(assets):
    with open(FILE, "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=FIELDS)
        writer.writeheader()
        writer.writerows(assets)


def choose(prompt, options):
    """Show numbered options and return the one the user picks."""
    for i, option in enumerate(options, 1):
        print(f"  {i}. {option}")
    while True:
        pick = input(prompt).strip()
        if pick.isdigit() and 1 <= int(pick) <= len(options):
            return options[int(pick) - 1]
        print("Please enter a number from the list.")


def next_id(assets):
    return str(max((int(a["id"]) for a in assets), default=0) + 1)


def add_asset(assets):
    asset = {
        "id": next_id(assets),
        "type": choose("Type: ", TYPES),
        "model": input("Model (e.g. Dell Latitude 3420): ").strip(),
        "serial": input("Serial number: ").strip(),
        "assigned_to": input("Assigned to (leave blank if none): ").strip() or "-",
        "status": choose("Status: ", STATUSES),
        "added_on": date.today().isoformat(),
    }
    if any(a["serial"].lower() == asset["serial"].lower() for a in assets):
        print("An asset with this serial number already exists.")
        return
    assets.append(asset)
    save_assets(assets)
    print(f"Added asset #{asset['id']}.")


def show(rows):
    if not rows:
        print("No assets found.")
        return
    print(f"{'ID':<4}{'Type':<10}{'Model':<24}{'Serial':<14}{'Assigned to':<14}{'Status'}")
    print("-" * 78)
    for a in rows:
        print(f"{a['id']:<4}{a['type']:<10}{a['model'][:22]:<24}{a['serial'][:12]:<14}"
              f"{a['assigned_to'][:12]:<14}{a['status']}")


def search_assets(assets):
    word = input("Search by model, serial, person or type: ").strip().lower()
    show([a for a in assets if word in " ".join(a.values()).lower()])


def update_status(assets):
    asset_id = input("Asset ID: ").strip()
    for a in assets:
        if a["id"] == asset_id:
            a["status"] = choose("New status: ", STATUSES)
            save_assets(assets)
            print("Status updated.")
            return
    print("No asset with that ID.")


def summary(assets):
    print(f"Total assets: {len(assets)}")
    for status in STATUSES:
        print(f"  {status}: {sum(1 for a in assets if a['status'] == status)}")


def main():
    assets = load_assets()
    actions = {
        "1": ("Add asset", lambda: add_asset(assets)),
        "2": ("Show all assets", lambda: show(assets)),
        "3": ("Search", lambda: search_assets(assets)),
        "4": ("Update status", lambda: update_status(assets)),
        "5": ("Summary report", lambda: summary(assets)),
    }
    while True:
        print("\n=== IT Asset Manager ===")
        for key, (name, _) in actions.items():
            print(f"{key}. {name}")
        print("0. Exit")
        choice = input("Choose: ").strip()
        if choice == "0":
            break
        if choice in actions:
            actions[choice][1]()
        else:
            print("Invalid choice.")


if __name__ == "__main__":
    main()
