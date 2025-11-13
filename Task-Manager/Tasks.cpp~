#include <iostream>
#include <queue>
#include <string>
using namespace std;

// Function to print current queue of tasks
void printQueue(queue<string> q) {
    cout << "\nToday's Schedule:\n";
    while (!q.empty()) {
        cout << "- " << q.front() << endl;
        q.pop();
    }
    cout << endl;
}

int main() {
    queue<string> schedule;
    int choice;
    string task;

    cout << "=== DAILY SCHEDULE PROGRAM ===\n";

    while (true) {
        cout << "\n1. Add a new task\n";
        cout << "2. Perform (remove) next task\n";
        cout << "3. View all remaining tasks\n";
        cout << "4. Exit\n";
        cout << "Enter your choice: ";
        cin >> choice;
        cin.ignore(); // to handle newline after integer input

        if (choice == 1) {
            cout << "Enter your task: ";
            getline(cin, task);
            schedule.push(task);
            cout << "Task added successfully!\n";
        }
        else if (choice == 2) {
            if (!schedule.empty()) {
                cout << "Performing: " << schedule.front() << endl;
                schedule.pop();

                if (schedule.empty()) {
                    cout << "\nYou've finished all your tasks!\n";
                }
            }
            else {
                cout << "No tasks remaining!\n";
            }
        }
        else if (choice == 3) {
            if (schedule.empty()) {
                cout << "\nNo tasks in your schedule.\n";
            } else {
                printQueue(schedule);
            }
        }
        else if (choice == 4) {
            cout << "Exiting program. Have a great day!\n";
            break;
        }
        else {
            cout << "Invalid choice! Try again.\n";
        }
    }

    return 0;
}
