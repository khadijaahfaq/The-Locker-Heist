# The-Locker-Heist
# The Locker Heist

CL1004 - Object Oriented Programming - Semester Project (BCS 3, Fall 26)

A single-player, menu-driven detective mystery game written in C++ (console). The player is a private detective who searches 7 locations and interviews 8 people in a cottage, collects letter tiles, places them on a virtual Scrabble board, solves two words (7 and 8 letters) and accuses the culprit before turns or credibility run out. The game uses a three-file structure (`heist.h`, `heist.cpp`, `main.cpp`) and no STL containers.

## Team

| Name | Roll number | Modules built |
|------|-------------|---------------|
| Khadija Ashfaq | 25F-0540 | 1, 2, 5, 7, 9, 11, 13 |
| Mehak Fatima | 25F-0799 | 3, 4, 6, 8, 10, 12, 14 |

## Modules

| # | Module | Folder |
|---|--------|--------|
| 1 | Setup, enums, structs (`Tile`, `Clue`, `Location`) | `modules/01_enums_structs` |
| 2 | Exception hierarchy (`GameException` + 8 child exceptions) | `modules/02_exceptions` |
| 3 | Utility functions and UI helpers | `modules/03_utility_ui` |
| 4 | Template `DynamicArray<T>` | `modules/04_dynamic_array` |
| 5 | `Character`, `Victim`, `Detective` | `modules/05_character_victim_detective` |
| 6 | Suspect groups (virtual inheritance) | `modules/06_suspect_groups` |
| 7 | `Partner` and `PA` (diamond problem) | `modules/07_partner_pa` |
| 8 | `Cook`, `Guard`, `Servant`, `OwnersChild` | `modules/08_househelp_child` |
| 9 | `TileRack` | `modules/09_tilerack` |
| 10 | `Scrabble` board | `modules/10_scrabble` |
| 11 | `Cottage` and `ScoreBoard` | `modules/11_cottage_scoreboard` |
| 12 | `GameEngine` core (Singleton, file loading, factory) | `modules/12_gameengine_core` |
| 13 | `GameEngine` gameplay (menus, turns, accuse, game over) | `modules/13_gameengine_gameplay` |
| 14 | `main.cpp`, text files, README, final testing | `modules/14_main_and_files` |

Each folder holds `part.h` (header part) and/or `part.cpp` (implementation part). `assemble.sh` / `assemble.bat` joins them into `heist.h` and `heist.cpp`.

## How to build and run

1. Put the six text files next to the program: `rules.txt`, `characters.txt`, `clue.txt`, `locations.txt`, `about.txt`, `scoreBoard.txt`.
2. Build the three files.
   - Visual Studio: create a C++ console project, add `heist.h`, `heist.cpp`, `main.cpp`, then build and run.
   - g++: `g++ -std=c++11 heist.cpp main.cpp -o heist` then `./heist`
3. To rebuild `heist.h` and `heist.cpp` from the module folders, run `./assemble.sh` (Windows: `assemble.bat`). `./assemble.sh N` builds modules 1 to N only.

## Controls

Everything is chosen by typing a number and pressing Enter.

| Menu | Options |
|------|---------|
| Main Menu | 1 New Game, 2 Leader/Score Board, 3 About, 4 Rules, 5 Exit |
| Game Menu | 1 Visit a Location, 2 Interview a Person, 3 View Scrabble Board (free), 4 Form a Word, 5 Accuse a Suspect, 6 Quit |
| Sub-menus | `0` goes back; searches and interviews ask `Y/N` |

## Features

- Seven locations (Word 1) and eight people (Word 2), each giving one letter and one board position.
- Random culprit among the seven suspects; the victim is interviewed but never a suspect.
- Interview locks by credibility: Victim 80, Child 75, Partners 50, PA 35, House help always open.
- Wrong word costs 10 credibility; wrong accusation or an incomplete word costs 5.
- Maximum 25 turns; viewing the board is free.
- Win by accusing the correct culprit; lose when credibility is zero or turns run out.
- Persistent leader/score board in `scoreBoard.txt` (result, credibility, turns left, culprit, date).
- Rules read from `rules.txt` with fallback to default values if the file is missing or corrupt.
- Custom exceptions (all messages start with `HEIST ERROR`) caught in `main()`.

## OOP concepts used

| Concept | Where |
|---------|-------|
| 3-file structure, structs, enums | `Tile`, `Clue`, `Location`, `WordRow`, `GameState`, `MenuChoice` |
| Inheritance and virtual inheritance (diamond) | `Suspect` > `BusinessRelations` / `CloseRelations` > `PA` |
| Abstract class, polymorphism, virtual destructor | `Character` (`display()`, `getMinCredibility()`) |
| Templates | `DynamicArray<T>` used by `Cottage`, `Scrabble`, `TileRack` |
| Deep copy | copy constructors and `operator=` of `DynamicArray`, `TileRack`, `Scrabble`, `Cottage` |
| Operator overloading | `==`, `<<`, `>>`, and `TileRack::operator+` |
| Friend function / friend class | stream operators, `GameEngine` friend of `Character` |
| Composition / aggregation / association | `GameEngine` owns `Detective`, `Cottage`, `Scrabble`, racks; `Cottage` holds `Location` array; `GameEngine` uses `ScoreBoard` |
| Singleton | `GameEngine::getInstance()` |
| Exception handling | `GameException` hierarchy |
| File handling | all six text files |

## Text files

| File | Purpose |
|------|---------|
| `characters.txt` | 8 lines (victim first): Name, Role, Nationality, W2Pos, 7 letter columns, isCulprit |
| `clue.txt` | 7 lines: Culprit_Role, Word_1 (7 letters), Word_2 (8 letters) |
| `locations.txt` | 7 lines: Place, W1Pos, 7 letter columns |
| `rules.txt` | turns, credibility and penalty values, win/lose conditions |
| `scoreBoard.txt` | one line per finished game |
| `about.txt` | team and game details |

## Deviations from the manual

- `characters.txt` has 8 lines, not 7, because the victim is stored as the first line and also gives a Word 2 letter.
- The 14 modules in this repository are our own code-based split of `heist.h` and `heist.cpp`, so they do not match the manual's module numbers one to one.
- `GameEngine` is declared in one place (module 12); module 13 only adds its gameplay functions in `heist.cpp`.
- `std::string` is used for text; no STL containers or algorithms are used.

## Known limitations

- An abandoned game (Quit) is not saved to the score board.
- Character names are read from `characters.txt`; there is no in-game prompt to add characters.
- Screen clearing uses `system("cls")` / `system("clear")`, which depends on the operating system.
- Only one game can be played at a time; the score board has no sorting or ranking.
- Detective names are limited to one word (spaces are replaced by `_` or `.`).

## Originality

All code in this repository was written by the team members listed above, and each member can explain any part of it.
