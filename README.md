# Hostel Management System (C)

A console-based hostel management system written in C as a first-semester university project. It manages room allocation for a 100-room hostel: allocating rooms to students, viewing occupancy, and freeing rooms — all through a menu-driven interface.

> Note: the source file is named `1st Semester Project.cpp`, but the code itself is written in C style (`stdio.h`, `struct`, `printf`/`scanf`). It compiles cleanly with g++ as shown below.

## Features

- Show total, occupied and vacant room counts (100 rooms)
- Allocate a room to a student (ID, name, age) with validation for invalid or already-occupied rooms
- View details of a specific room
- View the status of all rooms (occupied / vacant)
- Deallocate (free) a room

## Tech Stack

- **Language:** C (compiled with g++ due to the `.cpp` file extension)
- **Concepts:** Structures (`struct Student`, `struct Room`), arrays of structs, functions, loops, conditionals, menu-driven console I/O
- **Compiler:** g++ / GCC

## Project Structure

```
Hostel-Management-System/
├── 1st Semester Project.cpp   # Complete source code (C-style)
└── README.md
```

## How to Compile & Run

```bash
git clone https://github.com/Daimx1214/Hostel-Management-System.git
cd Hostel-Management-System

g++ "1st Semester Project.cpp" -o hostel
./hostel
```

On Windows, run `hostel.exe` instead of `./hostel`.

## How It Works

All 100 rooms start vacant. From the menu you can check occupancy, allocate a room by entering the room number and student details, inspect any room, list every room's status, or deallocate a room to mark it vacant again. Data is kept in memory for the session (no file persistence yet).

## Learning Outcomes

- Modelling real-world entities (student, room) with structures
- Managing collections of records with arrays of structs
- Building a validated, menu-driven console application

## Possible Extensions

- File handling to save/load allocations between runs
- Search student by ID
- Update student details
- Password-protected admin access

## Author

**Daim Ali** — BS Computer Science student at MNS University of Agriculture, Multan, focused on .NET development, problem solving and software engineering.

- Portfolio: https://daim-portfolio-wine.vercel.app
- LinkedIn: https://www.linkedin.com/in/daimx1214
- Fiverr: https://www.fiverr.com/daimx1214
- Email: daimx1214@gmail.com
