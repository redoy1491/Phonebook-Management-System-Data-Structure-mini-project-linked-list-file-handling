# Phonebook Management System (C · Linked List + File I/O)

[![Language](https://img.shields.io/badge/Language-C-00599C?logo=c&logoColor=white)](https://en.cppreference.com/w/c)
[![Data Structure](https://img.shields.io/badge/Data%20Structure-Linked%20List-2563EB)](#features)

Console Phonebook Management mini-project in **C** combining dynamic **linked list** node management with disk persistence (`load_data_file.txt`) so saved contacts reload automatically on startup.

---

## Features (`main.c`)

- **`load_data_from_file`**: Preloads existing contact entries from `load_data_file.txt` into the in-memory linked list on launch.
- **`Add_New_Contact`**: Inserts new contact nodes dynamically (`name`, `phone`).
- **`View_All_Contact`**: Displays all active records in the phonebook list.
- **`Search_Contact`**: Looks up contacts by name or phone number.
- **`Update_Contact` & `Delete_Contact`**: Modifies existing entries or removes deleted nodes from memory.

---

## Build & Run

```bash
git clone https://github.com/redoy1491/Phonebook-Management-System-Data-Structure-mini-project-linked-list-file-handling.git
cd Phonebook-Management-System-Data-Structure-mini-project-linked-list-file-handling

gcc main.c -o phonebook_ds
./phonebook_ds      # On Windows: phonebook_ds.exe
```

---

## Author

**Ashraful Islam Redoy** — Medical AI Researcher & Final-Year CSE Student, Daffodil International University

- Portfolio: [redoy1491.vercel.app](https://redoy1491.vercel.app/)
- GitHub: [@redoy1491](https://github.com/redoy1491)
- LinkedIn: [linkedin.com/in/redoy1491](https://www.linkedin.com/in/redoy1491/)
