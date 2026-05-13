# Movie Ticket Management System
> C++17 · xlnt (Excel) · CMake · macOS

---

## Quick Start (macOS)

```bash
# 1. Give the script permission to run
chmod +x setup_mac.sh

# 2. Run it — installs everything and builds the project
./setup_mac.sh

# 3. Run the program
./build/MovieTicket
```

---

## Default Login Accounts

| Username | Password  | Role     |
|----------|-----------|----------|
| admin    | admin123  | Admin    |
| kim      | kim123    | Admin    |
| rith     | rith123   | Admin    |
| neang    | neang123  | Customer |
| thirak   | thirak123 | Customer |
| neang    | neang123  | Customer |
| setya    | setya123  | Customer |

---

## Features

### All Users
- Login / Logout
- View movies with availability

### Customer
- Browse movies (paginated)
- Book tickets (choose seat count)
- View my tickets
- Cancel ticket

### Staff
- View all movies
- Add / Edit movies
- View all tickets

### Admin (all Staff features +)
- Delete movies
- Search / filter movies
- Manage users (add, remove, list)
- Revenue reports & statistics

---

## Data Files

All data is saved as real `.xlsx` Excel files in the `data/` folder:

```
data/
├── movies.xlsx    ← all movies
├── tickets.xlsx   ← all bookings
└── users.xlsx     ← user accounts
```

You can open these in Microsoft Excel or Numbers!

---

## Project Structure

```
MovieTicket/
├── CMakeLists.txt          ← build configuration
├── setup_mac.sh            ← one-click setup for macOS
├── include/
│   ├── User.h              ← User base class + Admin/Staff/Customer
│   ├── Movie.h             ← Movie data class
│   ├── Ticket.h            ← Ticket data class
│   ├── DataManager.h       ← Excel read/write (xlnt)
│   ├── AuthManager.h       ← Login/logout + user CRUD
│   └── MenuManager.h       ← All menus and UI
├── src/
│   ├── main.cpp            ← Entry point
│   ├── User.cpp            ← Role menu text
│   ├── Movie.cpp           
│   ├── Ticket.cpp          
│   ├── DataManager.cpp     ← xlnt Excel operations
│   ├── AuthManager.cpp     ← Auth logic
│   └── MenuManager.cpp     ← Full UI + all features
└── data/                   ← auto-created on first run
```

---

## OOP Concepts Used

| Concept       | Where                                     |
|---------------|-------------------------------------------|
| Classes       | User, Movie, Ticket, DataManager, etc.    |
| Inheritance   | Admin, Staff, Customer extend User        |
| Polymorphism  | `showMenu()` is virtual in User           |
| Encapsulation | Private fields, public methods            |
| Enum class    | `Role::ADMIN / STAFF / CUSTOMER`          |

---

## If Build Fails

**xlnt not found:**
```bash
# Try installing manually
git clone https://github.com/tfussell/xlnt.git /tmp/xlnt
cd /tmp/xlnt && mkdir build && cd build
cmake .. -DTESTS=OFF && make -j4 && sudo make install
```

**CMake not finding xlnt:**
Edit `CMakeLists.txt` and update this line to match your install path:
```cmake
set(XLNT_INCLUDE_DIR /opt/homebrew/include)   # for Apple Silicon
# OR
set(XLNT_INCLUDE_DIR /usr/local/include)       # for Intel Mac
```

**Apple Silicon vs Intel Mac:**
- Apple Silicon (M1/M2/M3): Homebrew installs to `/opt/homebrew`
- Intel Mac: Homebrew installs to `/usr/local`
