# Silent UAC Bypass (FodHelper)

A minimal, silent UAC bypass implementation in Python using the **FodHelper** technique (CVE-2018-0859). This method is designed to be as discreet as possible, avoiding the standard UAC dialog box and notifications.

## Features
- **Silent Execution**: No UAC popup, no notification bar.
- **Self-Cleaning**: Removes temporary files after execution.
- **Hidden File**: Sets the temporary executable as 'Hidden' in the file explorer.
- **Cross-Platform Check**: Gracefully handles execution on non-Windows systems.

## Prerequisites
- Windows 10 or 11 (Default UAC level or "Notify only when installing apps")
- Python 3.x
- `pywin32` (if running as a script, not needed if compiled to .exe)

## Installation

```bash
pip install pywin32