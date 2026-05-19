# Xerox Password Reset Tool

A small Python command-line tool that reproduces the 12-digit reset-code calculation from the Xerox Admin Password Reset Tool.

> [!IMPORTANT]
> Use this only for devices you own, administer, or are explicitly authorized to service.

## Overview

This project calculates a 12-digit code from two inputs:

- Xerox device serial number
- Page count / total impressions

The implementation is a Python replica of the calculation identified in the original VB6 executable. It is currently a console tool, not a graphical application.

## Features

- Computes the 12-digit reset code from serial number and page count.
- Preserves the fixed `4343` code prefix used by the original calculation.
- Includes the product-family constants found during static analysis.
- Defaults to the `First` family behavior used by the original Generate handler.
- Can be packaged into a single Windows `.exe` with PyInstaller.

## Requirements

- Python 3.10 or newer
- PyInstaller, only if you want to build the Windows executable

The script itself uses only Python standard-library modules.

## Usage

Run the script directly with Python:

```powershell
python .\password_reset.py ABC123456789 50000
```

Example output:

```text
Serial Number : ABC123456789
Page Count    : 50000
12-Digit Code : 434388654421
```

If no arguments are provided, the script prints usage information and a sample calculation.


## Project Structure

```text
.
├── password_reset.py              # Main CLI and reset-code calculation
├── XeroxPasswordResetTool.spec    # PyInstaller spec generated during packaging
├── dist\                          # Generated executable output
├── build\                         # PyInstaller build workspace
└── .gitignore                     # Python and build-output ignore rules
```

## Notes And Limitations

- The CLI accepts only `serial_number` and `page_count`; it does not expose a family selector.
- The current family detection returns `First`, matching the behavior documented in the script comments.
- The serial number suffix used by the calculation must be numeric because the last six characters are converted to a floating-point number.
- `build\`, `dist\`, and other generated packaging artifacts are ignored by Git.
