# to-do-list
import tkinter as tk
from tkinter import messagebox, ttk
import json
import os
from datetime import datetime, date

class TodoApp:
    def __init__(self, root):
        self.root = root
        self.root.title("To-Do List Pro")
        self.root.geometry("760x620")
        self.root.minsize(720, 560)

        self.filename = "tasks.json"
        self.tasks = []
        self.filtered_indices = []
        self.dark_mode = False

        self.colors = {
            "light": {
                "bg": "#f0f0f0",
                "panel": "#ffffff",
                "text": "#111111",
                "entry_bg": "#ffffff",
                "entry_fg": "#111111",
                "list_bg": "#ffffff",
                "list_fg": "#111111",
                "button_bg": "#e6e6e6",
                "button_fg": "#111111",
                "accent": "#4a90e2",
            },
            "dark": {
                "bg": "#1e1e1e",
                "panel": "#2a2a2a",
                "text": "#f2f2f2",
                "entry_bg": "#333333",
                "entry_fg": "#f2f2f2",
                "list_bg": "#2b2b2b",
                "list_fg": "#f2f2f2",
                "button_bg": "#3a3a3a",
                "button_fg": "#f2f2f2",
                "accent": "#7ab7ff",
            },
        }

        self.style = ttk.Style()
        try:
            self.style.theme_use("clam")
        except tk.TclError:
            pass

        self.load_tasks()
        self.setup_ui()
        self.apply_theme()
        self.refresh_listbox()
        self.check_reminders()

    def current_colors(self):
        return self.colors["dark"] if self.dark_mode else self.colors["light"]

    def setup_ui(self):
        top_frame = tk.Frame(self.root)
        top_frame.pack(fill="x", padx=12, pady=(12, 6))

        self.title_label = tk.Label(top_frame, text="To-Do List Pro", font=("Arial", 20, "bold"))
        self.title_label.pack(side=tk.LEFT)

        self.dark_btn = tk.Button(top_frame, text="Dark Mode", command=self.toggle_dark_mode, width=12)
        self.dark_btn.pack(side=tk.RIGHT)

        search_frame = tk.Frame(self.root)
        search_frame.pack(fill="x", padx=12, pady=6)

        tk.Label(search_frame, text="Search:").pack(side=tk.LEFT, padx=(0, 6))
        self.search_var = tk.StringVar()
        self.search_var.trace_add("write", lambda *_: self.refresh_listbox())
        self.search_entry = tk.Entry(search_frame, textvariable=self.search_var, width=32)
        self.search_entry.pack(side=tk.LEFT, padx=(0, 6))

        clear_search_btn = tk.Button(search_frame, text="Clear", command=self.clear_search, width=8)
        clear_search_btn.pack(side=tk.LEFT)

        input_frame = tk.Frame(self.root)
        input_frame.pack(fill="x", padx=12, pady=10)

        tk.Label(input_frame, text="Task:").grid(row=0, column=0, sticky="w")
        self.task_entry = tk.Entry(input_frame, width=40, font=("Arial", 11))
        self.task_entry.grid(row=1, column=0, padx=(0, 10), pady=(4, 0), sticky="we")
        self.task_entry.bind("<Return>", lambda e: self.add_task())

        tk.Label(input_frame, text="Due Date (DD-MM-YYYY):").grid(row=0, column=1, sticky="w")
        self.date_entry = tk.Entry(input_frame, width=18, font=("Arial", 11))
        self.date_entry.insert(0, "DD-MM-YYYY")
        self.date_entry.grid(row=1, column=1, padx=(0, 10), pady=(4, 0), sticky="we")

        tk.Label(input_frame, text="Priority:").grid(row=0, column=2, sticky="w")
        self.priority_var = tk.StringVar(value="Medium")
        self.priority_menu = tk.OptionMenu(input_frame, self.priority_var, "High", "Medium", "Low")
        self.priority_menu.config(width=10)
        self.priority_menu.grid(row=1, column=2, padx=(0, 10), pady=(4, 0), sticky="we")

        add_btn = tk.Button(input_frame, text="Add Task", command=self.add_task, width=12)
        add_btn.grid(row=1, column=3, pady=(4, 0), sticky="we")

        input_frame.grid_columnconfigure(0, weight=3)
        input_frame.grid_columnconfigure(1, weight=1)
        input_frame.grid_columnconfigure(2, weight=1)
        input_frame.grid_columnconfigure(3, weight=0)

        list_frame = tk.Frame(self.root)
        list_frame.pack(fill="both", expand=True, padx=12, pady=(6, 10))

        self.task_listbox = tk.Listbox(list_frame, font=("Arial", 11), activestyle="dotbox")
        self.task_listbox.pack(side=tk.LEFT, fill="both", expand=True)

        scrollbar = tk.Scrollbar(list_frame, command=self.task_listbox.yview)
        scrollbar.pack(side=tk.RIGHT, fill="y")
        self.task_listbox.config(yscrollcommand=scrollbar.set)

        self.task_listbox.bind("<Double-Button-1>", lambda e: self.mark_complete())

        btn_frame = tk.Frame(self.root)
        btn_frame.pack(fill="x", padx=12, pady=4)

        self.complete_btn = tk.Button(btn_frame, text="Mark Complete", command=self.mark_complete, width=14)
        self.complete_btn.pack(side=tk.LEFT, padx=(0, 8))

        self.delete_btn = tk.Button(btn_frame, text="Delete Task", command=self.delete_task, width=14)
        self.delete_btn.pack(side=tk.LEFT, padx=(0, 8))

        self.show_all_btn = tk.Button(btn_frame, text="Show All", command=self.show_all_tasks, width=12)
        self.show_all_btn.pack(side=tk.LEFT)

        stats_frame = tk.Frame(self.root)
        stats_frame.pack(fill="x", padx=12, pady=(6, 12))

        self.stats_label = tk.Label(stats_frame, text="Tasks: 0 | Completed: 0 | 0%")
        self.stats_label.pack(anchor="w", pady=(0, 6))

        self.progress = ttk.Progressbar(stats_frame, orient="horizontal", mode="determinate", maximum=100)
        self.progress.pack(fill="x")

    def apply_theme(self):
        c = self.current_colors()
        self.root.configure(bg=c["bg"])
        self.style.configure("TProgressbar", troughcolor=c["panel"], background=c["accent"])

        def color_widget(widget):
            if isinstance(widget, tk.Frame):
                widget.configure(bg=c["bg"])
            elif isinstance(widget, tk.Label):
                widget.configure(bg=c["bg"], fg=c["text"])
            elif isinstance(widget, tk.Entry):
                widget.configure(bg=c["entry_bg"], fg=c["entry_fg"], insertbackground=c["entry_fg"])
            elif isinstance(widget, tk.Listbox):
                widget.configure(
                    bg=c["list_bg"],
                    fg=c["list_fg"],
                    selectbackground=c["accent"],
                    selectforeground="#ffffff",
                )
            elif isinstance(widget, tk.Button):
                widget.configure(
                    bg=c["button_bg"],
                    fg=c["button_fg"],
                    activebackground=c["accent"],
                    activeforeground="#ffffff",
                )
            elif isinstance(widget, tk.OptionMenu):
                widget.configure(bg=c["button_bg"], fg=c["button_fg"], activebackground=c["accent"])
                widget["menu"].configure(bg=c["button_bg"], fg=c["button_fg"])

            for child in widget.winfo_children():
                color_widget(child)

        color_widget(self.root)
        self.dark_btn.configure(text="Light Mode" if self.dark_mode else "Dark Mode")

    def parse_due_date(self, text):
        text = text.strip()
        if not text or text.upper() == "DD-MM-YYYY":
            return ""
        return datetime.strptime(text, "%d-%m-%Y").date()

    def normalize_task(self, task):
        if isinstance(task, str):
            return {
                "task": task,
                "completed": False,
                "due_date": "",
                "priority": "Medium",
                "reminder_shown": False,
            }

        return {
            "task": str(task.get("task", "")).strip(),
            "completed": bool(task.get("completed", False)),
            "due_date": str(task.get("due_date", "")).strip(),
            "priority": task.get("priority", "Medium") if task.get("priority", "Medium") in {"High", "Medium", "Low"} else "Medium",
            "reminder_shown": bool(task.get("reminder_shown", False)),
        }

    def load_tasks(self):
        if os.path.exists(self.filename):
            try:
                with open(self.filename, "r", encoding="utf-8") as file:
                    data = json.load(file)
                if isinstance(data, list):
                    self.tasks = [self.normalize_task(item) for item in data]
                else:
                    self.tasks = []
            except (json.JSONDecodeError, OSError):
                self.tasks = []

    def save_tasks(self):
        with open(self.filename, "w", encoding="utf-8") as file:
            json.dump(self.tasks, file, indent=4)

    def clear_search(self):
        self.search_var.set("")
        self.search_entry.focus_set()

    def show_all_tasks(self):
        self.clear_search()

    def add_task(self):
        task_text = self.task_entry.get().strip()
        due_text = self.date_entry.get().strip()
        priority = self.priority_var.get()

        if not task_text:
            messagebox.showwarning("Warning", "Enter a task.")
            return

        due_date = ""
        if due_text and due_text.upper() != "DD-MM-YYYY":
            try:
                due_date = self.parse_due_date(due_text).strftime("%d-%m-%Y")
            except ValueError:
                messagebox.showwarning("Warning", "Use the date format DD-MM-YYYY.")
                return

        self.tasks.append({
            "task": task_text,
            "completed": False,
            "due_date": due_date,
            "priority": priority,
            "reminder_shown": False,
        })

        self.task_entry.delete(0, tk.END)
        self.date_entry.delete(0, tk.END)
        self.date_entry.insert(0, "DD-MM-YYYY")
        self.priority_var.set("Medium")
        self.save_tasks()
        self.refresh_listbox()

    def get_selected_index(self):
        selection = self.task_listbox.curselection()
        if not selection:
            return None
        listbox_index = selection[0]
        if listbox_index >= len(self.filtered_indices):
            return None
        return self.filtered_indices[listbox_index]

    def mark_complete(self):
        index = self.get_selected_index()
        if index is None:
            messagebox.showwarning("Warning", "Select a task first.")
            return

        self.tasks[index]["completed"] = True
        self.save_tasks()
        self.refresh_listbox()

    def delete_task(self):
        index = self.get_selected_index()
        if index is None:
            messagebox.showwarning("Warning", "Select a task first.")
            return

        del self.tasks[index]
        self.save_tasks()
        self.refresh_listbox()

    def refresh_listbox(self):
        search_term = self.search_var.get().strip().lower()

        self.task_listbox.delete(0, tk.END)
        self.filtered_indices = []

        for idx, task in enumerate(self.tasks):
            text = task["task"].lower()
            due = task.get("due_date", "")
            priority = task.get("priority", "Medium").lower()

            if search_term:
                haystack = f"{text} {due.lower()} {priority}"
                if search_term not in haystack:
                    continue

            status = "✓" if task.get("completed") else "☐"
            due_display = f"Due: {due}" if due else "No due date"
            display = f"{status} {task['task']}  |  {due_display}  |  Priority: {task.get('priority', 'Medium')}"
            if task.get("completed"):
                display += "  |  Done"

            self.task_listbox.insert(tk.END, display)
            self.filtered_indices.append(idx)

        self.update_stats()

    def update_stats(self):
        total = len(self.tasks)
        completed = sum(1 for task in self.tasks if task.get("completed"))
        percent = int((completed / total) * 100) if total else 0

        self.stats_label.config(text=f"Tasks: {total} | Completed: {completed} | {percent}%")
        self.progress["value"] = percent

    def check_reminders(self):
        today = date.today()
        alerts = []
        changed = False

        for task in self.tasks:
            if task.get("completed") or task.get("reminder_shown"):
                continue

            due_text = task.get("due_date", "")
            if not due_text:
                continue

            try:
                due_date = datetime.strptime(due_text, "%d-%m-%Y").date()
            except ValueError:
                continue

            if due_date <= today:
                status = "today" if due_date == today else "overdue"
                alerts.append(f"- {task['task']} ({status}, due {due_text})")
                task["reminder_shown"] = True
                changed = True

        if alerts:
            messagebox.showinfo("Reminder", "Tasks needing attention:\n\n" + "\n".join(alerts))

        if changed:
            self.save_tasks()

        self.root.after(60000, self.check_reminders)

    def toggle_dark_mode(self):
        self.dark_mode = not self.dark_mode
        self.apply_theme()

if __name__ == "__main__":
    root = tk.Tk()
    app = TodoApp(root)
    root.mainloop()
