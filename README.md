# Personal Library Manager

A desktop Java Swing application to manage someone's own personal collection of books and magazines. This is for learning OOP in a real GUI application.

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
| **Borrow / Return** | Enter a borrower's name when borrowing, and the Status column shows whether the item is Borrowed or Available. The borrower's name is kept out of the table for privacy. Items that are already borrowed are rejected with a clear message. |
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

The hardest bit was getting the GUI to sync with the model. When I reduced the model the only thing magazine had was the issue number. There was no publisher. It wouldn't compile for the form and table until I'd modified the old calls.

One thing that took me a while was the table sorter. Sorting only changes how rows are displayed, so the row you click is a different index in the table model. I had to use convertRowIndexToModel to find the right item, or Update, Delete and Borrow would act on the wrong one.

Also what took me a while to work out was saving to a CSV file. If you've got a comma in your title it will split that into separate columns unless you've got the value in quotes.

I found that having each class do one thing makes the code much nicer to read. Library is responsible for the storage and searching of the items. The GUI is responsible for displaying the items. The model classes are responsible for keeping their data safe.

I also found that I should write the model and library first, then the window. That makes it a lot easier to find your errors as they're in smaller chunks.

Abstraction: I use it in Libraryitem. It's an abstract class so you can't actually make a LibraryItem. Book and Magazine have to implement getType () and getDetails (). Inheritance is used for title, year and code for borrowing. They can all use super() for title, year and borrowing. 

Encapsulation: all the variables are private. The setters will refuse to set bad values. If you try to set a title that is blank or a year outside the range of 1450 to the current year then the setter will refuse to set it. All the setters are final as the constructors use them. 

Polymorphism: I use it in Library.search() and in the table where they take a LibraryItem. I also have Book.matches() which is used to check for author. Each class makes its own details text. I use the Borrowable interface with borrow(), returnItem() and isBorrowed() so that the borrow and return buttons will work for any item. There is no copy of the data in the gui. The table is simply recreated from the Library if anything changes.
