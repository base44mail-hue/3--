# 3++ Standalone Installation Guide
## No Python? No Problem. Zero Nonsense.

Welcome to the 3++ Standalone! This version is a compiled binary, meaning you **don't need Python** installed on your machine to run it.

### 1. Fast Installation
To install 3++ globally as a standalone tool:

1. Open your terminal in the folder containing `3pp.exe` (found in the `dist` folder).
2. Run the installer command:
   ```bash
   .\3pp.exe install
   ```
3. **Restart your terminal** to activate the global command.

**What happens during installation:**
- 3++ installs itself to `C:\3pp\3pp.exe`.
- It registers `.3pp` files in the Windows Registry.
- It adds `C:\3pp` to your Windows PATH so you can use `3pp` from **anywhere**.

### 2. Double-Click Magic
Because 3++ is now a standalone executable, double-clicking a `.3pp` file is faster and more reliable than ever. Each script will show the custom 3++ icon!

### 3. Verifying Installation
Type this in any terminal:
```bash
3pp version
```
*Expected Output: 3++ Standalone CLI v3.0.0*

### 4. Using 3++
- **Instant Speed**: 3++ now "pre-thinks" your code before running it, making execution nearly instant.
- **Database Power**: Use `db` commands to create and manage SQLite databases.
- **GUI Creation**: Build Windows windows with `gui` commands (labels, buttons, entries).
- **Web Development**: Start a local web server with `web serve`.
- **Language Bridge**: Run Python or JS code directly inside your 3++ scripts using `bridge`.
- **Custom Commands**: Register your own functions as global commands with the `command` keyword.
- **Interactive Console (REPL)**: Just type `3pp` to start the color-coded standalone shell.
- **Running a Script**: `3pp run yourfile.3pp` or simply `3pp yourfile.3pp`
- **Help**: Type `help` in the console to see all 100+ available commands!
- **Editing**: `3pp edit yourfile.3pp`

### 5. Advanced Examples
**Database Example:**
```3pp
launch
  db open "mydata.db"
  db run "CREATE TABLE IF NOT EXISTS users (name TEXT)"
  db run "INSERT INTO users VALUES ('Alice')"
  db get "SELECT * FROM users" -> mylist
  show mylist
  db close
done
```

**GUI Example:**
```3pp
launch
  make greet
    show "Hello from the GUI!"
  finish
  gui window "My App"
  gui label "Welcome to 3++"
  gui button "Click Me" calls greet
  gui show
done
```

### 5. Why Standalone?
- **Zero Dependencies**: No Python, no libraries, just one EXE.
- **Faster Startups**: The interpreter is pre-compiled.
- **Portable**: You can copy `3pp.exe` to a USB drive and it will work on any Windows PC.

Enjoy the ultimate 3++ experience!
