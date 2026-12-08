# Canvas Backup Tool
This desktop app extracts Canvas (the learning management system) course export packages (.imscc files) and automatically organizes course materials into logical module folders matching the original course outline. This tool can benefit instructors and instructional designers by backing up course content offline without clicking through each course file and Canvas page or assignment.

## Installation
- No third party packages are required.
- Requires Python 3.10+ and standard library only (tkinter, zipfile, pathlib, shutil).

## Usage
### 1. Launch the application
- From an IDE, run `run_me.py`
- From a terminal, cd to the folder where you added the Canvas Backup Tool (in Windows, you can right click the folder to 'copy as path').
  - It will look similar to `cd "C:\Users\Name\Documents\folder_name"`
  - Enter `python run_me.py`

A 700x550 app will launch showing a "treeview" of the folder the script is located in:

<img width="659" height="550" alt="Interface of Canvas Backup Tool displays a file explorer" src="https://github.com/user-attachments/assets/914741ec-4d0f-4371-a420-598fd02c11a1" />

### 2. Select file and output folder
Assuming you have downloaded the export package from your Canvas course into this same folder, select that .imscc file and destination folder. In my screenshot example, I've selected the **test folder** and the **Canvas_Commons_Example.imscc**, which is included for your first walkthrough.

<img width="667" height="550" alt="Screenshot of Canvas Backup Tool displays selected file and output folder with status message File select. Run backup. There is a Run backup button." src="https://github.com/user-attachments/assets/e9a86314-6229-4efe-820d-a3fab462d298" />

### 3. Run backup
Once the file and output folder has been selected, click the Run Backup button. When it has finished processing, the status message will update to share the number of extracted modules.

<img width="660" height="561" alt="Interface's status message is updated to Complete! Extracted 6 modules. Open summary_log.txt" src="https://github.com/user-attachments/assets/2d714e55-6616-4007-bc4b-1046cf61f893" />

### Optional: Explore extracted items through app
You can use the embedded file explorer to check module folders and open items. In this example, modules are named after chapters and contain html files (Canvas pages and assignments) and any associated course files (like powerpoint slides).

<img width="883" height="482" alt="Interface shows Chapter 2 folder expanded to view course files." src="https://github.com/user-attachments/assets/92d87f8b-1918-46ec-a1e5-b0dcc98b0e1a" />

### Optional: View summary log
Double click on summary_log.txt to check which items are missing. In this example, there were associated quizzes and discussions that are associated with each module, however the Canvas Backup Tool cannot copy these over.

<img width="632" height="767" alt="Screenshot of a document for Canvas Backup Summary Log shows missing Canvas items." src="https://github.com/user-attachments/assets/12a7f6b7-4076-401e-8cc9-2b83b9d0c954" />

## Code Examples
If you want to integrate the extraction and parsing code directly into your own scripts, import `run_backup_process` from `main.py` and try out this test:

```python
from main import run_backup_process

# define paths to your export package and output directory
test_file = "test/Canvas_Commons_Example.imscc"
test_output = "course_backup"

# run extraction and organization
results = run_backup_process(test_file, test_output)

# print summary results
print(f"Extracted {results['modules_count']} modules.")
print(f"Copied {results['files_copied']} files.")
print(f"Summary log: {results['report_file']}")
```

## Known issues
- When selecting long file paths, the dynamic grid column causes the status label to shift across the bottom row.
- If the .imscc file is selected before an output folder is, the status prompt prematurely states: **File selected. Run backup**
- Quizzes and discussion boards cannot be saved as raw offline files so the tool logs these in the summary_log.txt under their corresponding module names.

## Acknowledgements
- Dr. Chris Harding for all the help and feedback, especially on FileExplorer treeview implementation and upcoming changes I plan to make.
