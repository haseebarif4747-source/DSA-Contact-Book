# Contact Book Management System — C++

A console-based contact management application developed as a **Data Structures and Algorithms (DSA)** project. It uses a custom singly linked list to store contacts and keep them in alphabetical order.

## Features

- Add contacts with a name, phone number, and email address.
- Insert contacts in alphabetical order.
- Search by name using case-insensitive comparison.
- Edit and delete existing contacts.
- Save and load contact records using a text file.
- Export contacts to CSV.
- Validate input and prevent empty or duplicate names.
- Manage linked-list nodes using dynamic memory allocation.

## Data Structure

### Custom Singly Linked List

The application implements its own singly linked list rather than relying on a built-in linked-list container.

Each node stores:

| Field | Purpose |
|---|---|
| `name` | Contact name |
| `phone` | Phone number |
| `email` | Email address |
| `next` | Pointer to the next node |

Contacts are inserted in alphabetical order using a custom case-insensitive comparison function.

## Application Menu

1. Add Contact
2. Display Contacts
3. Search Contact
4. Edit Contact
5. Delete Contact
6. Save Contacts
7. Load Contacts
8. Export CSV
0. Exit

## Concepts Demonstrated

- Singly linked lists and node traversal
- Pointers and dynamic memory allocation
- Sorted insertion and searching
- Editing and deleting nodes
- File handling with `ifstream` and `ofstream`
- Input validation
- CSV export

## Requirements

- C++ compiler (GCC / MinGW)
- Visual Studio Code or another C++ editor/IDE

## Build and Run

1. Clone or download this repository.
2. Open the C++ source file in your editor.
3. Compile it with GCC. Replace the filename below with the actual source filename if needed.

```bash
g++ ContactBook.cpp -o ContactBook
```

Run on Windows:

```powershell
.\ContactBook.exe
```

Run on Linux:

```bash
./ContactBook
```

## Data Files

- `contacts.txt` — saved contact records.
- `contacts.csv` — exported contact data.

These files are created in the program's working directory when the relevant operations are used.

## Complexity Notes

The linked-list approach makes insertion and deletion dependent on finding the relevant position. Searching and traversal are linear in the number of contacts. Sorted insertion also requires traversal to find the correct position.

## Author

**Haseeb Arif**  
BS Information Technology — University of Mianwali

**Project type:** University DSA coursework  
**Language:** C++
