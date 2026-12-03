# Hostel Room Allocation and Resident Management System

## 1. Project Title and Problem Statement

### Project Title

**Hostel Room Allocation and Resident Management System**

### Problem Statement

The Hostel Room Allocation and Resident Management System is a menu-driven C program developed to manage hostel rooms and resident records efficiently.

Each resident record contains the Student ID, student name, programme and semester, gender, contact number, room number, and hostel fee payment status.

Each room record contains the room number, block name, room capacity, number of occupied beds, and room status.

The program provides options to add and display room details, register residents, allocate available rooms, vacate rooms, search for residents, display vacant and occupied rooms, modify resident details, record hostel fee payments, generate block-wise resident reports, and store and retrieve records using files.

The system also prevents allocation when a room is full and ensures that the same student is not assigned to multiple rooms.

---

## 2. Team Details

**Team Name:** TechVengers  
**Batch Number:** 16  
**Course:** Programming in C  
**Semester:** I - B.Tech. CSE

### Team Members

| S.No. | Name | SAP ID |
|---|---|---|
| 1 | Yashashwee Sharma | 590032011 |
| 2 | Arnav Dhyani | 590042199 |
| 3 | Shivansh Joshi | 590035018 |

---

## 3. Objectives and Features of the Program

### Objectives

- To develop a menu-driven hostel management system using C.
- To maintain hostel room and resident records.
- To allocate rooms according to availability and capacity.
- To prevent the same student from being allocated multiple rooms.
- To prevent room allocation when the selected room is full.
- To provide searching and modification of resident records.
- To maintain hostel fee payment status.
- To generate block-wise resident reports.
- To store and retrieve records using files.
- To implement the project using modular programming.

### Features

1. Add and display room details.
2. Register a resident.
3. Allocate an available room.
4. Vacate a room.
5. Search for a resident.
6. Display vacant and occupied rooms.
7. Modify resident details.
8. Record hostel fee payment.
9. Generate block-wise resident reports.
10. Store and retrieve records using files.
11. Prevent allocation when a room is full.
12. Prevent the same student from being assigned to multiple rooms.

---

## 4. Algorithm, Pseudocode and Flowchart

### Main Algorithm

1. Start the program.
2. Load previously stored hostel records from files.
3. Display the main menu.
4. Accept the user's choice.
5. Perform the operation corresponding to the selected choice.
6. Update room or resident records wherever required.
7. Return to the main menu.
8. Repeat the process until the user selects Exit.
9. Save the updated records into files.
10. Stop the program.

### Pseudocode

```text
START

Load room and resident records

REPEAT

    Display Main Menu
    Input choice

    IF choice = 1
        Add and display room details

    ELSE IF choice = 2
        Register a resident

    ELSE IF choice = 3
        Allocate an available room

    ELSE IF choice = 4
        Vacate a room

    ELSE IF choice = 5
        Search for a resident

    ELSE IF choice = 6
        Display vacant and occupied rooms

    ELSE IF choice = 7
        Modify resident details

    ELSE IF choice = 8
        Record hostel fee payment

    ELSE IF choice = 9
        Generate block-wise resident report

    ELSE IF choice = 10
        Store and retrieve records using files

    ELSE IF choice = 0
        Save records
        Exit program

    ELSE
        Display "Invalid Choice"

UNTIL choice = 0

STOP
```

### Room Allocation Algorithm

1. Enter the Student ID.
2. Search for the resident using the Student ID.
3. Check whether the resident already has an allocated room.
4. If a room is already allocated, reject the new allocation.
5. Enter the required room number.
6. Search for the entered room number.
7. Compare the number of occupied beds with the room capacity.
8. If the room is full, reject the allocation.
9. Otherwise, assign the room to the resident.
10. Increase the number of occupied beds by one.
11. Update the room status.
12. Display a successful room allocation message.

### Flowchart

```text
                 +---------+
                 |  START  |
                 +----+----+
                      |
                      v
              +---------------+
              | Load Records  |
              +-------+-------+
                      |
                      v
              +---------------+
              | Display Menu  |
              +-------+-------+
                      |
                      v
              +---------------+
              | Enter Choice  |
              +-------+-------+
                      |
                      v
            +---------------------+
            | Perform Selected    |
            | Operation           |
            +----------+----------+
                       |
                       v
                 +-----------+
                 |   Exit?   |
                 +-----+-----+
                    /     \
                  No       Yes
                  |         |
                  |         v
                  |   +-------------+
                  |   | Save Records|
                  |   +------+------+
                  |          |
                  +----------+ 
                             |
                             v
                        +---------+
                        |  STOP   |
                        +---------+
```

---

## 5. C Programming Concepts Used

The following C programming concepts are used in this project:

- **Structures:** Used to store room and resident information in an organized form.
- **Arrays:** Used to manage multiple room and resident records.
- **Strings:** Used to store student names, programme, gender, contact number, block name, and other text information.
- **Functions:** Used to divide the program into smaller and reusable modules.
- **Pointers:** Used for accessing and managing data efficiently.
- **Dynamic Memory Allocation:** Used to allocate memory according to the number of records required.
- **File Handling:** Used to permanently store and retrieve room and resident records.
- **Loops:** Used for searching, displaying, and processing multiple records.
- **Conditional Statements:** Used for validation and decision making.
- **Switch Statement:** Used to implement the menu-driven interface.
- **Modular Programming:** Used to divide the complete program into separate modules handled by different team members.

---

## 6. Instructions to Compile and Execute the Program

### Requirements

- GCC compiler or any standard C compiler
- Command Prompt/Terminal or a C programming IDE
- All project source files stored in the same directory

### Compilation

Open the terminal or command prompt in the folder containing the source files.

Compile the complete modular program using:

```bash
gcc main.c student1.c student2.c student3.c -o hostel
```

### Execution on Windows

```bash
hostel.exe
```

### Execution on Linux/macOS

```bash
./hostel
```

After execution, the main menu of the **Hostel Room Allocation and Resident Management System** will appear on the screen.

---

## 7. Sample Test Cases with Expected and Actual Outputs

| Test Case | Input / Operation | Expected Output | Actual Output |
|---|---|---|---|
| 1 | Add Room 101, Block A, Capacity 2 | Room added successfully | Room added successfully |
| 2 | Register a new resident | Resident registered successfully | Resident registered successfully |
| 3 | Allocate Room 101 to a registered resident | Room allocated successfully | Room allocated successfully |
| 4 | Allocate another room to the same resident | Allocation denied | Allocation denied |
| 5 | Allocate a resident to a full room | Room is full | Room is full |
| 6 | Search using a valid Student ID | Resident details displayed | Resident details displayed |
| 7 | Vacate an allotted room | Room vacated successfully | Room vacated successfully |
| 8 | Record hostel fee payment | Fee status updated | Fee status updated |
| 9 | Search using an invalid Student ID | Resident not found | Resident not found |
| 10 | Generate report for Block A | Residents of Block A displayed | Residents of Block A displayed |

---

## Conclusion

The **Hostel Room Allocation and Resident Management System** provides a simple and effective way to manage hostel rooms and resident records using the C programming language.

The project demonstrates the practical use of structures, arrays, strings, functions, pointers, dynamic memory allocation, file handling, loops, conditional statements, switch statements, and modular programming.

The system helps manage room allocation, resident information, room availability, hostel fee payments, and block-wise reports while preventing invalid room allocations.

---

**Developed by Team TechVengers - Batch 16**
