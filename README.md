# Hospital Management System

A console-based hospital management application written in C. The program manages three types of records:

- Patient appointments
- Doctor registrations
- Medical test bookings

All functionality is implemented in a single source file, `main.c`, and data is stored in local binary `.DAT` files created at runtime.

## Overview

This project provides a simple menu-driven interface for basic hospital administration tasks. After signing in, the user can navigate to separate sections for patients, doctors, and medical tests.

The application is designed for a Windows-style console environment and uses `conio.h` functions such as `getch()` and `getche()`.

## Features

### Patient Section

- Place a new appointment
- Modify an existing appointment
- Search appointments by patient name
- List all appointments
- Delete an appointment record
- Filter appointments by doctor
- Filter appointments by date

### Doctor Section

- Register a new doctor
- Modify doctor information
- Search doctors by name
- List all registered doctors
- Delete a doctor record
- Filter doctors by department

### Medical Test Section

- Book a medical test
- List booked tests
- Delete a test record
- Filter tests by test name
- Filter tests by date

## Project Structure

This repository is intentionally small:

- `main.c` - complete application source code
- `README.md` - project documentation

At runtime, the program may create:

- `pat.DAT` - patient appointment records
- `doc.DAT` - doctor records
- `medtest.DAT` - medical test records

## Data Model

The program uses three C structures:

- `struct patient`
- `struct doctor`
- `struct medtest`

Records are written directly to binary files using `fwrite()` and loaded with `fread()`.

## Login

The current program uses hardcoded demo credentials.

Accepted user IDs:

- `rana`
- `jahir`
- `abdullah`
- `aman`
- `group2`

Accepted passwords:

- `12345`
- `aman`

## Requirements

- Windows console environment, or a compiler/toolchain that supports `conio.h`
- A C compiler such as GCC (MinGW/MSYS2) or Turbo C compatible alternatives

## Build

Example using GCC:

```bash
gcc -Wall -Wextra -pedantic -std=c11 main.c -o main.exe
```

## Run

```bash
./main.exe
```

Or on Windows Command Prompt:

```bat
main.exe
```

## How It Works

1. The program starts with a welcome screen and login prompt.
2. After successful authentication, the main menu is shown.
3. The user selects one of the management sections:
   - Patient
   - Doctor
   - Medical Test
4. Each section provides create, search, list, update, and delete-style operations depending on the module.

## Notes About Persistence

- Data is stored locally in binary files.
- If the data files do not exist, the program creates them automatically.
- Because the program writes raw structs to disk, the saved data depends on the current struct layout and compiler behavior.

## Current Limitations

This project works as a student-scale console prototype, but it has a number of technical limitations in its current form:

- All code is contained in one file
- Input handling is unsafe in multiple places (`gets`, unbounded `%s`)
- Credentials are hardcoded
- The code is tied to Windows console behavior
- Error handling and validation are limited
- Some delete and menu-return paths contain logic issues
- Binary file storage is not portable across future struct changes

## Possible Improvements

- Split the code into modules such as authentication, patient management, doctor management, and test management
- Replace unsafe input functions with bounded input handling
- Fix record deletion and menu navigation logic
- Add validation for phone numbers, dates, and IDs
- Replace hardcoded credentials with file-based or database-backed authentication
- Add test coverage for file operations and menu flows
- Migrate from raw binary files to a safer storage format or database

## Educational Value

This project is useful for practicing:

- C structs
- File handling with `fopen`, `fread`, `fwrite`, `remove`, and `rename`
- Menu-driven console applications
- Basic CRUD-style record management

## Authoring Context

The code appears to be a course-style hospital management project intended for learning purposes rather than production deployment.
