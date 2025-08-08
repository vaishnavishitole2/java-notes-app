# 📝 Java Notes App

> A simple, elegant text-based notes manager built with Java, demonstrating file I/O, exception handling, and a clean CLI interface.

---

## ✨ Features

- Add notes with **append mode**: save notes persistently without overwriting existing ones.
- View all saved notes with numbering and clear formatting.
- Automatic resource management using **try-with-resources**.
- Robust exception handling for file operations.
- User-friendly command-line menu for seamless interaction.

---

## 🛠 Technologies Used

- Java SE 8+
- Core Java I/O classes: `FileReader`, `FileWriter`, `BufferedReader`, `BufferedWriter`, `PrintWriter`
- Console-based input/output (CLI)

---

## 🚀 Getting Started

### Prerequisites

- Java Development Kit (JDK) 8 or later installed
- Command line or terminal access

### Installation & Running

1. **Clone or download** this repository.
2. Open your terminal and navigate to the project directory:


---

## 🎮 Usage



- Choose `1` to add a new note.
- Choose `2` to list all saved notes.
- Choose `3` to exit the app gracefully.

---

## 📁 File Handling Details

- Notes are saved in the `notes.txt` file (auto-created in the project directory).
- Uses **append mode** (`FileWriter(file, true)`) to add notes without erasing previous ones.
- Reads notes line-by-line efficiently using `BufferedReader`.

---

## ⚠️ Exception Handling

- Handles missing notes file gracefully (`FileNotFoundException`).
- Catches and reports file read/write errors (`IOException`).
- Uses try-with-resources to ensure streams are closed automatically, preventing resource leaks.

---

## 🤝 Contributing

Contributions are welcome! Feel free to:

- Add new features (edit, delete, search notes)
- Improve existing functionalities
- Enhance user experience and UI

Please fork the repo and create a pull request.

---


---

Happy coding! 🚀


