# A professional productivity tool to manage tasks, set priorities, and track progress.
import json
from datetime import datetime

class DailyPlanner:
    def __init__(self, file="tasks.json"):
        self.file = file
        self.tasks = self._load_data()

    def add_task(self, title, priority="Medium"):
        task = {"title": title, "priority": priority, "status": "Pending", "date": str(datetime.now().date())}
        self.tasks.append(task)
        self._save_data()
        print(f"✅ Task Added: {title}")

    def show_plan(self):
        print(f"\n📅 Plan for {datetime.now().date()}:")
        for i, t in enumerate(self.tasks):
            print(f"{i+1}. [{t['status']}] {t['title']} (Priority: {t['priority']})")

    def _save_data(self):
        with open(self.file, "w") as f:
            json.dump(self.tasks, f, indent=4)

    def _load_data(self):
        try:
            with open(self.file, "r") as f: return json.load(f)
        except FileNotFoundError: return []

# Usage
planner = DailyPlanner()
planner.add_task("Code GitHub Project", "High")
planner.show_plan()
