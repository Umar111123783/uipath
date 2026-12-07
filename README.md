app_offline.py — Offline UiPath-to-PAD Robin Converter Documentation

  

  

Scope: Technical reference for app_offline.py and all files directly associated with its offline Streamlit runtime.


  

  

  
1. Overview

  

app_offline.py is a 100% offline Streamlit web application that converts UiPath Studio packages (.nupkg or .zip) into Microsoft Power Automate Desktop (PAD) Classic Robin scripts without any LLM calls, API keys, or internet connectivity.


  

Instead of probabilistic AI generation, the engine uses:


  

  
Deterministic XML AST parsing & tag dispatch in Python (xml.etree.ElementTree)

  
Regex-based .NET/VB.NET-to-Robin transpilation

  
Rule-driven migration diagnostics via JSON rules

  
Static syntax & schema validation via Node.js (check-flows.js) against the PAD Action Knowledge Base

  
Local SQLite caching for verified "Golden Flows" and training dataset exports

  

  

  
2. Associated Files Inventory

  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
File	Role	Interaction with app_offline.py
run_offline.bat	Windows Launcher	Starts streamlit run app_offline.py --server.port 8505.
app_offline.py	Streamlit Web UI	Entry point providing sidebar package loading and 3 tabs (Converter, Golden DB, Templates).
robin_converter.py	AST Transpiler & Validator Wrapper	Imported directly for deep_scan_project, xaml_to_robin, validate_robin, analyze_xaml_diagnostics, and generate_template_robin.
robin_db.py	SQLite Persistence Layer	Imported directly for Golden Flow caching, activity pattern listing, and dataset export.
robin_database.db	SQLite Database	Stores golden_flows, activity_patterns, and system_method_patterns tables.
migration_rules.json	Diagnostic Rules Config	Read by analyze_xaml_diagnostics() to flag unsupported/enterprise UiPath activities.
check-flows.js	Static PAD Syntax Checker	Executed via node by validate_robin() to catch paste-breaking Robin errors.
PAD_Robin_ActionKB.json	PAD Action Schema KB	Passed to check-flows.js to validate action IDs, parameters, enums, and error handling.
data/ (golden_training_openai.jsonl, golden_training_alpaca.json)	Input & Export Folder	Default sidebar directory for .nupkg/.zip packages and destination for exported AI training datasets.

  

  

NOTE


  

  robin_converter.py optionally re-exports UniversalConversionEngine from core/conversion_engine.py, but app_offline.py does not invoke that modular 7-stage pipeline; it uses the self-contained functions inside robin_converter.py directly.


  

  

  
3. End-to-End Architecture & Data Flow

  

  

  
4. How to Run

  
Prerequisites

  

  
Python 3.10+ with streamlit installed (pip install streamlit)

  
Node.js on PATH (required by validate_robin() to execute check-flows.js)

  

  
Launch Commands

  

  
Via batch file (port 8505):
  
bat
run_offline.bat

  

  
Via Streamlit CLI (default port 8501):
  
powershell
streamlit run app_offline.py

  

  
Seed / rebuild the SQLite database standalone:
  
powershell
python robin_db.py

  

  

  

  
5. UI Walkthrough (app_offline.py)

  
Sidebar: Package Source (lines 63–99)

  

  
Browse Local Directory: Defaults to data/ if present in the working directory, otherwise ~/Downloads. Lists .nupkg and .zip files and opens the selection in memory using zipfile.ZipFile.

  
Upload .nupkg File: Accepts .nupkg or .zip uploads via st.sidebar.file_uploader.

  

  
Tab 1: Offline Package Converter (lines 100–230)

  

  
Deep Scan (deep_scan_project): Discovers all .xaml workflows across folders, computes a complexity badge (SIMPLE, INTERMEDIATE, ADVANCED, ENTERPRISE) and numeric score, and converts every workflow.

  
Conversion Scope:
  
  

  
Master Unified Flow (shown when total_workflows > 1): Combines Main.xaml with all subflows inlined as **REGION <Name> ... **ENDREGION blocks (stripping CALL statements) so the entire bot pastes into PAD's Main tab in one step.

  
Individual Workflows: Lets you inspect and download a single .xaml conversion.

  

  
Golden Cache Check (get_golden_flow): Checks robin_database.db by SHA-256 hash of the XAML (or fallback package/file name). If a cached flow exists, displays a badge and "Reset to Golden Database" button.

  
Validation & Migration Diagnostics:
  
  

  
Runs validate_robin() and displays pass status (0 syntax errors) or validation notices.

  
Runs analyze_xaml_diagnostics() and renders expandable warning/info cards from migration_rules.json.

  

  
Editor & Exports: Provides an editable text area for Ctrl+A → Ctrl+C pasting into PAD Standard (Classic Robin) flows, plus buttons to download .robin, download all workflows as .zip, save to robin_database.db, or view the source XAML.

  

  
Tab 2: Golden Flows Database & Registry (lines 231–275)

  

  
Lists all entries in golden_flows, allowing preview, .robin download, or deletion.

  
Displays all seeded activity_patterns from robin_database.db.

  
Provides "Export Golden Training Datasets" (export_training_dataset()), writing validated (is_validated = 1) flows to data/golden_training_openai.jsonl and data/golden_training_alpaca.json.

  

  
Tab 3: Pre-built Golden Templates (lines 276–299)

  

Generates ready-to-paste .robin templates via generate_template_robin() for five recipes:


  

  
folder_backup

  
excel_report

  
outlook_attachments

  
input_and_decision

  
sales_api_report

  

  

  
6. Deterministic Rule Engine (robin_converter.py)

  

Python determines which rule to apply without an LLM through explicit AST traversal, tag matching, and regex transpilation:


  
A. XAML AST & Tag Dispatch (xaml_to_robin, lines 267–994)

  

  
Variable & Type Extraction (lines 277–323): Scans <Variable>, <Property>, and <DelegateInArgument> nodes and maps .NET types (DataTable, List/Array, Int/Double, Bool, String) to PAD variable initializers.

  
Namespace-Stripped Tag Matching (walk, lines 348–931): clean_tag(element.tag) strips XML namespaces (e.g., ui:ReadPDFText → ReadPDFText), then dispatches by exact tag name:
  
  

  
UI / Dialogs: InputDialog, MessageBox, CustomInput, NApplicationCard/OpenApplication, NKeyboardShortcuts/SendHotkey, NTypeInto/TypeInto, NCheckState, NClick/Click

  
Control Flow: If, Switch, ForEachRow/ForEachRowX, ForEach, While/DoWhile, Delay, Throw

  
Data & Assignments: BuildDataTable, Assign, DeserializeJson/DeserializeJsonArray

  
Excel: ExcelProcessScopeX/ExcelApplicationCard/ExcelApplicationScope, ExcelGetWorkbookSheet/GetWorkbookSheet, ReadRange/ReadRangeX, WriteRange/WriteRangeX/WriteCell (auto-closing opened Excel instances at lines 939–944)

  
Files, PDF, Web, System, Scripting: CreateDirectory/CreateFolder, WriteTextFile, ReadTextFile, ReadPDFText, GetPDFPageCount, HttpClient/NetHttpRequest, KillProcess/TerminateProcess, LogMessage/WriteLine, InvokeCode, InvokePowerShell, InvokeWorkflowFile

  
Fallback (lines 917–929): Unrecognized non-structural tags emit # Activity: <DisplayName> [<tag>] and register any OutArgument variables.

  

  

  
B. Expression & .NET Method Transpilers

  

  
clean_condition_expr() (lines 81–153): Converts String.IsNullOrEmpty, .Split(...), .Equals(...), .Item(...), AndAlso/OrElse/Not, ==/!= into PAD IF/LOOP WHILE conditions.

  
clean_vb_string_to_robin() (lines 156–214): Escapes apostrophes/backslashes/percent signs, resolves Path.Combine, converts vbCrLf/Environment.NewLine, and joins +/& string concatenations into $'''...''' with %var% interpolations.

  
Assign Regex Transpilers (lines 505–587): Translates Directory.GetFiles(...) → Folder.GetFiles, Path.GetFileNameWithoutExtension → .NameWithoutExtension, Path.GetFileName → .Name, .Count() → .Count, and .Split(...)(index) → Text.SplitText.SplitWithDelimiter.

  
parse_uipath_shortcut() (lines 216–247): Maps [d(ctrl)]...[u(ctrl)] and [k(enter)] notation to PAD {Control}(...) / {Return} syntax.

  

  
C. Self-Healing Validation Loop (lines 969–994)

  

xaml_to_robin runs validate_robin(full_code) up to 5 rounds. Whenever check-flows.js reports "variable <name> is used but never set", Python extracts <name> via regex and injects SET <name> TO $'''''' at the top of the script.


  
D. Migration Diagnostics (analyze_xaml_diagnostics, lines 26–73)

  

Loads diagnostic_rules from migration_rules.json and matches:


  

  
Substring patterns in rule["trigger_patterns"] against raw XAML text.

  
XML element tags in rule["trigger_tags"] against the parsed AST.

  

  

  
7. Static Validator (check-flows.js)

  

check-flows.js is invoked via node check-flows.js PAD_Robin_ActionKB.json _tmp_validate.robin from validate_robin() (lines 1162–1186).


  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
Component	Lines	Checks Performed
scan(text)	18–87	Strips # / /#...#/ comments; validates $'''...''' strings, apostrophe escaping (\'), backslash-before-% (\\%), lone %, and %...% expressions.
parseAction(s)	90–99	Extracts actionId, Name: Value input arguments, and => Var outputs.
checkRobin(...)	104–286	Tracks defined vs. used variables (128–159); enforces PAD keyword/identifier rules (117–126); checks BLOCK/ON BLOCK ERROR/ON ERROR, **REGION, CASE, and ELSE IF structure (161–247); validates every action ID, input parameter, output parameter, and enum value against PAD_Robin_ActionKB.json (249–284).
CLI Runner	290–306	Prints error summary per .robin file and exits 0 when 0 errors occur.

  

  
8. Database Schema (robin_db.py & robin_database.db)

  

robin_db.py initializes three tables in robin_database.db:


  

  
golden_flows (lines 27–41): Stores cached/user-verified flows keyed by pkg_hash (SHA-256 of xaml_content), along with pkg_name, pkg_version, xaml_name, robin_script, is_validated, source, notes, and timestamps.

  
activity_patterns (lines 44–56): Stores seeded enterprise UiPath-to-PAD templates across Excel, Email, PDF, Web, Database, FileSystem, UI, Browser, and System categories (populated by seed_enterprise_patterns()).

  
system_method_patterns (lines 59–67): Stores .NET regex-to-Robin transpilation patterns (populated by seed_system_method_patterns()).
