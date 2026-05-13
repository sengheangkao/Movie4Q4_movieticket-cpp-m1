cmake_minimum_required(VERSION 3.15)
project(MovieTicket)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

# ── Find xlnt (installed via Homebrew) ─────────────────────────────────────
find_package(xlnt QUIET)

if(NOT xlnt_FOUND)
    # fallback: manually point to Homebrew xlnt
    set(XLNT_INCLUDE_DIR /opt/homebrew/include)
    set(XLNT_LIB_DIR     /opt/homebrew/lib)
endif()

# ── Collect all source files ────────────────────────────────────────────────
set(SOURCES
    src/main.cpp
    src/User.cpp
    src/Movie.cpp
    src/Ticket.cpp
    src/DataManager.cpp
    src/AuthManager.cpp
    src/MenuManager.cpp
)

add_executable(MovieTicket ${SOURCES})

# ── Include paths ───────────────────────────────────────────────────────────
target_include_directories(MovieTicket PRIVATE
    ${CMAKE_SOURCE_DIR}/include
    ${XLNT_INCLUDE_DIR}
)

# ── Link libraries ───────────────────────────────────────────────────────────
if(xlnt_FOUND)
    target_link_libraries(MovieTicket PRIVATE xlnt::xlnt)
else()
    target_link_directories(MovieTicket PRIVATE ${XLNT_LIB_DIR})
    target_link_libraries(MovieTicket PRIVATE xlnt)
endif()
