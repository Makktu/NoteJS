# NoteJS

A lightweight, single-file JavaScript, C and Python scratchpad for quick code testing and experimentation.

## Overview

NoteJS is a scratchpad built with vanilla JavaScript that provides a simple, distraction-free environment for testing code snippets.
It runs directly in the browser.
The application is contained in a single HTML file. It loads the editor and optional C and Python toolchains from public CDNs without requiring installation or a local server.

## Features

- **Single HTML File**: No installation or server, just open and use
- **Language Modes**: Switch between JavaScript, C and Python using the toolbar dropdown. Each mode retains its own working document while the page is open.
- **C Compilation**: Compile C17 with Clang in WebAssembly and run the executable locally, including standard input, output, errors and compiler warnings.
- **Python Execution**: Run CPython in WebAssembly using the latest stable Pyodide release, with standard input, output, tracebacks and Python packages.
- **File Save & Open**: Open local JavaScript, C and Python files, manually save changes with standard file operations (Save, Save As), and create new files
- **Autosave**: Automatic real-time saving to disk when a file is open, with a dedicated toolbar on/off toggle
- **Two-Panel Layout**: Code editor on the left, console output on the right
- **Syntax Highlighting**: Full syntax highlighting with customizable themes
- **Theme Selection**: Choose from multiple editor themes including Darcula, Material, Dracula, Monokai, and more
- **Font Size Controls**: Adjust font size separately for both code editor and output panels
- **IntelliSense**: Code completion for keywords, built-in functions, and user-defined variables
- **Autocomplete Toggle**: Option to turn off code completion to practice manual coding skills
- **Console Capture**: All console output (log, error, warn) is displayed in the output panel
- **Auto-indentation**: Proper code formatting with smart indentation
- **Keyboard Shortcuts**: Ctrl+Enter/Cmd+Enter to run, Ctrl+S/Cmd+S to save, Ctrl+Shift+S/Cmd+Shift+S for Save As, Ctrl+O/Cmd+O to open, Tab for completion/indentation
- **Error Reporting**: Clear display of runtime and syntax errors
- **Persistent Settings**: Your theme, font size, autosave, and autocomplete preferences are remembered between sessions
- **Copy Buttons**: Easily copy code or output with a single click
- **Dark Theme**: Easy on the eyes with customizable dark and light editor themes

## Why NoteJS?

NoteJS was created with a few key principles in mind:

1. **Simplicity First**: No complex setup or configuration
2. **No Installation**: Runs locally in the browser, loading editor and compiler assets as needed
3. **Instant Feedback**: Run your code and see results immediately
4. **Distraction-Free**: Focus on your code without unnecessary features
5. **Cross-Platform**: Works on any device with a modern browser

## Usage

1. Download the single HTML file (`index.html`). Nothing else needs to be installed.
2. Open it in any modern browser.
3. Select JavaScript, C or Python from the toolbar, then start writing in the left panel or open an existing file (`Open` button or `Ctrl+O`/`Cmd+O`).
4. Save your work manually with `Save` (`Ctrl+S`/`Cmd+S`) or `Save As...` (`Ctrl+Shift+S`/`Cmd+Shift+S`).
5. Enable `Autosave` in the toolbar to automatically save changes to your file as you type.
6. Run the code with the Run button or `Ctrl+Enter`/`Cmd+Enter`.
7. See the output in the right panel.

## C Mode

Select **C** in the toolbar. The editor starts with a working `main` function and uses C syntax highlighting, formatting, autocomplete and indentation. The Run button and existing keyboard shortcut compile and run your code in the right pane.

For example, enter the following program and type `21` in the Standard input field before running.

```c
#include <stdio.h>

int main(void) {
  int number;
  if (scanf("%d", &number) == 1) {
    printf("Double: %d\n", number * 2);
  }
  return 0;
}
```

The output is `Double: 42`. Input is supplied before each run, and ends at EOF. Compiler errors and warnings include clickable line and column badges. Use **Stop** to interrupt a running C program. Programs also stop after 10 seconds or 256 KB of output.

C mode uses a real Clang compiler targeting WebAssembly (C17), with a browser WASI runtime and the C standard library. The first run downloads the toolchain from a CDN and may take a moment. Source code and stdin are processed locally in the browser. Standard console operations, arithmetic, pointers, arrays, structures, memory allocation and common library functions work within the browser sandbox. Native OS-specific APIs, host filesystem access and multi-file projects are outside the scope of the scratchpad.

## Python Mode

Select **Python** in the toolbar. Run standard Python scripts in the right pane, with Python syntax highlighting, autocomplete, four-space indentation, Black formatting and clickable traceback locations. The dropdown shows the actual Python version after the interpreter loads.

For example, enter `Ada` in the Standard input field before running:

```python
name = input("What is your name? ")
print(f"Hello, {name}!")
```

Python uses the latest stable browser-supported CPython release provided by [Pyodide](https://pyodide.org/). NoteJS checks for the current stable Pyodide release when starting the Python worker and uses a verified stable release if the release lookup is unavailable. The interpreter, optional packages and formatter are downloaded on demand, so the first run and first format operation may take a moment. The interpreter runs locally in the browser; input is supplied before each run and ends at EOF. Each run has a fresh script namespace. The standard library and supported Pyodide packages (such as NumPy) are available within the browser environment.

Use **Stop** to interrupt a running program. As in C mode, execution is limited to 10 seconds and 256 KB of output. Native OS-specific Python modules and access to the host filesystem are outside the scope of the browser scratchpad.

## File Operations & Autosave

- **Open File**: Open any `.js`, `.c`, `.h`, `.py`, or text file from your computer using the `Open` button or `Ctrl+O`/`Cmd+O`.
- **Save File**: Save modifications directly to the current file with the `Save` button or `Ctrl+S`/`Cmd+S`. If no file is open, you will be prompted to choose a save destination.
- **Save As**: Save your current code as a new file at any time using `Save As...` or `Ctrl+Shift+S`/`Cmd+Shift+S`.
- **Autosave**: Toggle autosave on or off using the switch in the top toolbar. When turned on and a file is active, your changes are automatically saved to disk a second after you stop typing.
- **File Status Badge**: Shows current file name, unsaved changes indicator (`●`), and live save status timestamps.

## Customization Options

NoteJS offers several customization options:

### Theme Selection

- Click the theme dropdown next to the NoteJS logo to choose from multiple editor themes
- Themes seamlessly style the **entire application** (headers, buttons, background, output console, modals, dropdowns, and hints) for a unified aesthetic
- Options include:
  - **Night Owl**: A true dark, deep-blue theme inspired by VS Code's Night Owl
  - **Darcula**: Classic JetBrains dark theme
  - **Material**: Material Design dark slate
  - **Dracula**: Popular vibrant purple/pink dark theme
  - **Monokai**: Classic warm high-contrast dark theme
  - **Nord**: Arctic cool bluish-gray palette
  - **Solarized**: Solarized Dark cyan/teal aesthetic
  - **Tomorrow Night**: High-contrast pure black theme (default)
  - **Ambiance**: Warm dark espresso/olive palette
  - **Eclipse**: Crisp clean light theme
  - **IntelliJ**: Modern light gray IntelliJ theme

### Font Size Controls

- Adjust the font size for the code editor using the dropdown in the code panel
- Separately control the font size for the output panel
- Font sizes range from 12px to 24px

### Autocomplete Toggle

- Turn code completion on or off using the toggle switch in the code panel
- Practice your coding skills without assistance when turned off
- All preferences are saved between sessions

### Autosave Toggle

- Turn automatic saving on or off directly from the toolbar switch
- Remembers your preference across browser sessions

## Code Formatting & Live Auto-Indentation

NoteJS includes JavaScript, C and Python code formatters and live smart indentation:

- **Format Code**: Click the **✨ Format** button in the code pane or press `Shift+Alt+F` / `Cmd+Option+F` (or `Cmd+Shift+F` / `Ctrl+Alt+L`) to instantly format and beautify your code.
- **Smart Live Auto-Indentation**:
  - Hitting `Enter` between curly braces `{}` (e.g. `function foo() { | }`), brackets `[]`, or parentheses `()` automatically expands them into a clean 3-line block with your cursor indented on the middle line and the closing delimiter aligned with the parent scope.
  - Pressing `Enter` after any block statement (`if`, `for`, `while`, `function`, `=>`) automatically indents the next line.
  - Electric delimiters: typing `}`, `]`, or `)` automatically aligns the line to its matching opening bracket.
- **Indentation Controls**:
  - `Tab`: Indent selection or insert a soft tab (two spaces for JavaScript and C, four for Python).
  - `Shift+Tab`: Outdent / unindent selected lines.

## Error Reporting & Click-to-Jump Navigation

NoteJS provides precise, line-referenced error diagnostics:

- **Exact Line & Column Mapping**: Runtime errors (`ReferenceError`, `TypeError`, `RangeError`, custom exceptions) and syntax errors automatically extract and display their source line and column (e.g. `ReferenceError: working is not defined line 14:3`).
- **Click-to-Jump**: Clicking on any error line badge in the output console immediately jumps the editor cursor to that line and scrolls it into view.
- **Visual Error Flashing**: The offending line in the editor is highlighted with a temporary highlight flash for quick visual localization.
- **Console Error Integration**: Manual `console.error(...)` calls also display their originating source line badge.

## Code Completion

NoteJS features intelligent code completion:

- Start typing and see suggestions for both built-in functions and your own variables
- Press Tab or Ctrl+Space to trigger completion manually
- Navigate suggestions with arrow keys
- User-defined variables and functions are highlighted differently from built-in ones
- Autocomplete is context-aware and won't interfere when typing brackets or braces

## Keyboard Shortcuts

- **Ctrl+Enter / Cmd+Enter**: Execute code
- **Ctrl+S / Cmd+S**: Save current file
- **Ctrl+Shift+S / Cmd+Shift+S**: Save As (new file)
- **Ctrl+O / Cmd+O**: Open file
- **Shift+Alt+F / Cmd+Option+F**: Format code (also `Cmd+Shift+F` / `Ctrl+Alt+L`)
- **Tab**: Indent code / soft tab / complete suggestion
- **Shift+Tab**: Outdent code
- **Ctrl+Space**: Force show code completion
- **Escape**: Close modals

## Compatibility

NoteJS works in all modern browsers, including:

- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari

*Note: Native direct-to-disk saving and autosave use the standard File System Access API (supported in Chrome, Edge, Opera). In browsers without File System Access API, fallback download and file reading are seamlessly provided.*

## Project Ethos

NoteJS embraces the philosophy that the best tools are the simplest ones.
Inspired by the humble sticky note or scrap paper, NoteJS provides just enough functionality
to be useful without the complexity and overhead of larger development environments.

The application is built with vanilla JavaScript - no frameworks, no build systems, no package managers required to use it. This keeps the tool lightweight, portable, and focused on its core purpose: quickly testing code snippets.

## Future Plans

Will always maintain the simplicity of a single HTML file, no matter how large it might get,

Future enhancements may include:

- Multiple tabs for working on several snippets
- Enhanced console output with interactive objects
- Find/Replace functionality
- Wider choice of themes
- Customizable keyboard shortcuts
- Localization
- Additional language support (Go, etc.)

## License

MIT License - feel free to use, modify, and distribute as you see fit.

## Acknowledgments

- Inspired by browser developer tools and the simplicity of paper notes
- Uses [CodeMirror](https://codemirror.net/) for editor functionality (loaded via CDN)
- Python mode uses [Pyodide](https://pyodide.org/) and the [Black formatter](https://black.readthedocs.io/).
- C mode uses [YoWASP Clang](https://github.com/YoWASP/clang), [browser_wasi_shim](https://github.com/bjorn3/browser_wasi_shim), and [clang-format for WebAssembly](https://github.com/wasm-fmt/clang-format), loaded on demand via CDN.
