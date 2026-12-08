# Developer's Documentation for the Canvas Backup Tool
## Overview
The **Canvas Backup Tool** is a desktop app designed to unpack a Canvas course .imscc (IMS Common Cartridge) export package, copy raw files, and organize them into folders matching the online course outline.

These IMS Common Cartridge export packages compresses all course content into an .imscc ZIP archive accompanied by a central XML manifest (imsmanifest.xml). In its raw export state, file relationships are assigned by reference IDs and directories. This tool parses that structure, copies assets into organized local folders, and generates a summary log documenting what was copied and what could not be exported.

## Project Specs
This application is split into 2 files in the project root:
- `run_me.py` is the Tkinter GUI (classes `FileExplorer` and `CanvasBackupApp`).
- `main.py` is the backend process (`run_backup_process` with XML/ZIP helpers), which can be run standalone via its CLI test block.

### Technical flow
This diagram outlines the technical flow from input to processing to output:
<img width="4244" height="2360" alt="Diagram showing the Canvas Backup Tool technical flow from an .imscc input file, through extraction, XML parsing, folder organization, and temp cleanup, to organized module folders and a summary log." src="https://github.com/user-attachments/assets/893bfaf2-b111-461f-ab29-7d3fe1f0ed61" />

#### Steps
* **Input:** A Canvas course export package (.imscc file)
* **Processing:**
  * **Unzip/extract package:** Extracts the .imscc archive into a temporary folder.
  * **Parse XML:** Reads imsmanifest.xml to create a resource dictionary, module list, and match resource IDs to course files.
  * **Organize Content:** Creates  module folders and copies associated files into them.
  * **Cleanup:** Deletes the temporary extraction folder.
* **Output:** Module folders containing the course files with a summary log listing extraction counts and missing items.

### User activity flow

This is how each user action maps to the underlying code:

1. **Launch** (`run_me.py`)
   * `CanvasBackupApp(Tk)` initializes a window using Tkinter's `grid` manager and embeds `FileExplorer(ttk.Frame)` rooted at `Path.cwd()`.
   * `FileExplorer` populates the `ttk.Treeview` using `Path.iterdir()` and maps each tree item ID to its `Path` object in `self.paths`.

2. **Select .imscc File and Output Folder** (`on_tree_select`)
   * Clicking an item in the tree triggers `<<TreeviewSelect>>` to `on_tree_select()`.
   * If `path.is_dir()`, `output_dir_var` is updated.
   * If `path.is_file()` and `path.suffix.lower() == ".imscc"`, `imscc_path_var` is updated.
   * Any other file type updates `status_var` with a prompt to pick a valid .imscc file or folder.

3. **Run Backup** (`run_backup` to `run_backup_process`)
   * Clicking Run Backup calls `CanvasBackupApp.run_backup()`, which validates both paths and calls `main.run_backup_process(imscc_file, output_folder)`.
   * Inside `main.py`:
     1. `extract_imscc()` unzips the .imscc package into a temporary directory (`temp_dir="temp"`)
     2. `parse_manifest()` runs a two-pass parse on `imsmanifest.xml`:
        * `build_resource_dict()` maps resource `identifier` IDs to `href` file paths.
        * `extract_modules()` locates and loops through `<organization>` and `<item>` nodes to build a list of modules and child item references.
     3. `build_module_folders()` cleans up titles via `clean_filename()`, creates numbered folders (`01_Module_Name`), copies matched files with `shutil.copy2()`, and records any missing items in `summary_log.txt`
     4. `cleanup_temp_dir()` removes the temporary extraction folder via `shutil.rmtree(temp_dir)`
   * `run_backup_process()` returns `{"modules_count": int, "files_copied": int, "report_file": str}`

4. **Review Results** (`refresh` and `_double_click`)
   * `run_backup()` calls `self.explorer.refresh()` to reload the treeview so the new module folders and `summary_log.txt` appear immediately.
   * Double-clicking any file triggers `FileExplorer._double_click()` to `_open_file()`

## Known Issues
* When selecting long file paths, the dynamic grid column causes the status label to shift across the bottom row.
* If the .imscc file is selected before an output folder is, the status prompt prematurely states: File selected. Run backup
* Quizzes and discussion boards cannot be saved as raw offline files so the tool logs these in the summary_log.txt under their corresponding module names.

## Future Work
* Parse quiz and discussion XML files into readable HTML or markdown files so they can be backed up.

## Ongoing Development
* Test `parse_manifest()` against a wider variety of Canvas .imscc exports.
* Add a compact `tkinter.scrolledtext` widget at the bottom of `CanvasBackupApp` to automatically load and display `summary_log.txt` after extraction finishes, instead of requiring the user to open the file.
* Change the single-screen selection into a 3-step wizard with a `Next` / `Start over` button so users only see relevant items at each step.
* Allow users to navigate above `Path.cwd()` so .imscc files outside the project folder can be selected.
* Add a "New Folder" button or right-click menu so users can create a destination folder directly inside the app.
