Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `pyguard.py` starts.** The Python is older than 3.9. Install a newer one.

## Hooks

- **The hooks never fire.** On Windows they run `py -3`, the Python launcher the python.org installer adds; elsewhere they fall back to `python3`. Check with `py -3 --version` (Windows) or `python3 --version`. Restart the agent after installing the plugin.
- **A hook refused `python3`.** That is on purpose on Windows: `python3` there is usually the Store stub. Use `python` or `py -3`.
