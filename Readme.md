# NotesApp

A simple command-line Java application to add and view notes, storing them in a local text file.

## Features

- Add new notes
- View all saved notes
- Notes are stored in `notes.txt` in the same directory

## Usage

### 1. Compile
javac NotesApp.java
### 2. Run
java NotesApp

### 3. Menu Options

- **1. Add Note**: Enter your note and it will be saved to `notes.txt`.
- **2. View Notes**: Displays all notes saved so far.
- **3. Exit**: Closes the application.

## File Structure

- [`NotesApp.java`](NotesApp.java): Main application source code
- [`notes.txt`](notes.txt): Stores your notes (created automatically)

## Example

```
==== Notes App ====
1. Add Note
2. View Notes
3. Exit
Choose an option: 1
Enter your note: Buy groceries
✅ Note saved successfully!

==== Notes App ====
1. Add Note
2. View Notes
3. Exit
Choose an option: 2

📒 Your Notes:
- Buy groceries