# todo-cli-todo.py-README.md
import json
import os

FILE_NAME = "tasks.json"

def load_tasks():
    if os.path.exists(FILE_NAME):
        with open(FILE_NAME, "r") as f:
            return json.load(f)
    return []

def save_tasks(tasks):
    with open(FILE_NAME, "w") as f:
        json.dump(tasks, f, indent=4)

def show_tasks(tasks):
    if not tasks:
        print("✅ No tasks yet!")
    else:
        print("\n📋 Your Tasks:")
        for i, task in enumerate(tasks, start=1):
            status = "✔️" if task["done"] else "❌"
            print(f"{i}. {task['title']} [{status}]")
    print()

def add_task(tasks):
    title = input("Enter task title: ")
    tasks.append({"title": title, "done": False})
    save_tasks(tasks)
    print("Task added! ✅")

def mark_done(tasks):
    show_tasks(tasks)
    try:
        choice = int(input("Enter task number to mark as done: "))
        tasks[choice - 1]["done"] = True
        save_tasks(tasks)
        print("Task marked as done ✔️")
    except (ValueError, IndexError):
        print("Invalid choice!")

def delete_task(tasks):
    show_tasks(tasks)
    try:
        choice = int(input("Enter task number to delete: "))
        deleted = tasks.pop(choice - 1)
        save_tasks(tasks)
        print(f"Task '{deleted['title']}' deleted 🗑️")
    except (ValueError, IndexError):
        print("Invalid choice!")

def menu():
    tasks = load_tasks()
    while True:
        print("\n--- TO-DO LIST ---")
        print("1. Show tasks")
        print("2. Add task")
        print("3. Mark task as done")
        print("4. Delete task")
        print("5. Exit")

        choice = input("Choose an option: ")
        if choice == "1":
            show_tasks(tasks)
        elif choice == "2":
            add_task(tasks)
        elif choice == "3":
            mark_done(tasks)
        elif choice == "4":
            delete_task(tasks)
        elif choice == "5":
            print("Goodbye 👋")
            break
        else:
            print("Invalid option, try again!")

if __name__ == "__main__":
    menu()
