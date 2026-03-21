# Times CMIC Timesheet Auto-Fill Bookmarklet

A bookmarklet that automatically fills in timesheet data on the EHRMS system (Times) using data from your clipboard.

## Supported Page

```
https://srv1.ehrms.jp/times_cmicgroup/TMS040_DAILY_SUBMISSION_HANDLE.do
```

The bookmarklet will not run on any other URL.

## Setup

### 1. Register the Bookmarklet

Copy the contents of [times_auto_bookmarklet.js](times_auto_bookmarklet.js) and create a new bookmark in your browser. Paste the code directly into the URL field of the bookmark.

### 2. Prepare Clipboard Data

Copy data in the following format to your clipboard. **Blocks must be separated by blank lines.**

```
[Block 1] Work hours (tab-separated)
09:00 AM\t06:00 PM

[Block 2] Break times (tab-separated, multiple lines allowed)
12:00 PM\t01:00 PM

[Block 3] Commute flag (Y, N, or Z)
Y

[Block 4] Project work hours (tab-separated, multiple lines allowed)
PROJECT_CODE\tACTIVITY_CODE\t01:30
```

#### Commute Flag Values

| Value | Meaning                                            |
|-------|----------------------------------------------------|
| `Y`   | With transportation expense (commute)              |
| `N`   | Without transportation expense (remote work, etc.) |
| `Z`   | Not specified                                      |

#### Time Formats

- **Work hours & break times**: `HH:MM AM/PM` (e.g. `09:00 AM`, `06:30 PM`)
- **Project hours**: `HH:MM` (e.g. `01:30`, `08:00`)

### 3. Run

Open the daily submission page in Times and click the registered bookmarklet.
An overlay will appear while processing, and the bookmarklet will automatically fill in all fields and navigate to the confirmation screen.

## What It Does

1. Reads data from clipboard and validates the format
2. Enters work start and end times
3. Enters break times (supports multiple entries)
4. Selects the commute option
5. Matches project hours by project code and activity, then fills them in
6. Deletes rows with `0:00` hours
7. Automatically navigates to the confirmation screen

## Notes

- Do not interact with the page while the bookmarklet is running.
- Browser clipboard access permission is required.
- Project codes must be registered in the system. Any unmatched entries will be shown as warnings.
- Supports both dark mode and light mode.
