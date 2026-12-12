# Personal Library Manager

A desktop app written in Java Swing for keeping track of a personal collection of books and magazines. It was built to practice object-oriented design (abstraction, inheritance, encapsulation, polymorphism and interfaces) in a working GUI.

**Author:** Camz Lourence L. Estillore<br>
**Section:** G7<br>
**Course:** Object Oriented Programming (CSIT227)

![Personal Library Manager screenshot](docs/screenshot.png)

![UML class diagram](docs/uml.png)

## Features

| Area | What it does |
|---|---|
| **Manage items** | Add books and magazines with a validated form, edit the selected row, or delete it after a confirmation dialog. Invalid input is rejected with a clear message and the item stays unchanged. |
| **Search** | Filter by title or author (case-insensitive) with the **Search** button or the **Enter** key. **Clear** resets the table. A counter shows how many items match. |
| **Borrow / Return** | Enter a borrower's name when borrowing, and the Status column shows who has the item. Items that are already borrowed are rejected with a clear message. |
| **Details view** | Double-click a row to see every field of the item, including who borrowed it. |
| **Sorting** | Click any column header to sort. ID and Year sort as numbers. |
| **Save / Load** | Save the library to a CSV file and load it again later. A bad file never replaces the current library, and the error names the line that failed. |
| **Menu bar** | **File > Save, Load, Exit** (`Ctrl+S` and `Ctrl+O` also work). |

Books store a title, author, year and genre. Magazines store a title, year and issue number.

## Input validation

- Title cannot be empty, and a book's author cannot be empty.
- Year must be a whole number between 1450 and the current year.
- A magazine's issue number must be a whole number of 1 or more.
- Borrower name cannot be empty.
- Invalid input shows an error dialog. The application does not crash.

## Requirements

- JDK 17 or newer
- IntelliJ IDEA (optional, for development)

## How to Run

**IntelliJ IDEA**

1. Open the `LibraryManager` folder as a project.
2. Open `src/com/library/Main.java`.
3. Click the green Run icon next to `main`.

**Command line (macOS / Linux)**

```
mkdir -p out
javac -d out $(find src -name "*.java")
java -cp out com.library.Main
```

**Command line (Windows PowerShell)**

```
mkdir -Force out
javac -d out (Get-ChildItem -Recurse src -Filter *.java).FullName
java -cp out com.library.Main
```

## Project Structure

```
LibraryManager/
├── src/com/library/
│   ├── Main.java
│   ├── model/      LibraryItem, Borrowable, Book, Magazine
│   ├── service/    Library
│   └── ui/         MainFrame, ItemFormPanel
├── docs/
│   ├── screenshot.png
│   └── uml.png
├── .gitignore
└── README.md
```

The GUI never keeps its own list of items. `MainFrame` asks `Library` for them and redraws the table every time something changes.

## Design

| OOP principle | Where it is used |
|---|---|
| **Abstraction** | `LibraryItem` is abstract and declares `getDetails()` and `getType()`, so every item type has to describe itself. |
| **Inheritance** | `Book` and `Magazine` extend `LibraryItem` and reuse its title, year and borrowing logic through `super(...)`. |
| **Encapsulation** | All fields are private. Setters validate their input (blank title, author or genre, year range, issue number below 1) and are `final` because the constructors call them. `Library.getAll()` returns an unmodifiable list. |
| **Polymorphism** | `getDetails()` is called through a `LibraryItem` reference when you double-click a row, and `Book.matches()` also checks the author when `Library.search()` runs. |
| **Interface** | `Borrowable` defines `borrow`, `returnItem` and `isBorrowed`. `LibraryItem` implements it, so both `Book` and `Magazine` can be borrowed. |

## Reflection

The hardest thing was synchronizing the GUI with the model. When i reduced the model the only thing magazine had was the number of the issue. There was no publisher. Until i modified the old calls it wont compile for the form and table.

One thing that took me a while to figure out was the sorter of the table. If you sort the row you clicked on can be a different index in the table model. You have to use convertRowIndexToModel.

Also what took me a while was saving to csv file. If you have a comma in your title it will split it into columns unless you use quotes to wrap the value.

I found that having each class do one thing makes the code nicer to read. So Library does storing and searching of items. The gui shows the items. The model classes make sure they keep their data safe.

I also found that i should write the model and Library first. Then the window. Makes it easier to find your errors as they're in smaller pieces.

Abstraction. I use it in libraryItem. It's an abstract class so you can't make a LibraryItem. Book and Magazine need to implement getType, getDetails. Inheritance for title, year and code for borrowing. They can use super(). for title, year and borrowing. Encapsulation. All the variables are private. The setters will refuse to set bad values. If you try to set a title that is empty or a year not in range between 1450 and current year. The setters are all final. As the constructors use them. Polymorphism i use it in Library.search() and in the table they take a LibraryItem. Also Book.matches() where it checks for author. They make their own details text in each class. I use the Borrowable interface. With borrow(), returnItem() and isBorrowed() so the borrow and return buttons can work for any item. There is no copy of the data in the gui. It recreates the table from the Library if anything changes.
