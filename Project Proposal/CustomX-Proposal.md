# PROJECT PROPOSAL

## CustomX

### Procedural Rifle Generation and Customization Workbench

| Project information | Details |
| :--- | :--- |
| Project type | Offline desktop application |
| Academic tracks | Data Structures and Algorithms (DSA CCP) and Software Requirements Engineering (SRE) |
| Programming language | C++17 |
| Main graphics library | raylib 5.x |
| Data storage | CSV files |
| Build environment | GCC (MSYS2 UCRT64) and build.bat |
| Group members | Rehan Ali 011 \| Danyal Butt 015 \| Maarij Khawar 004 \| Omar Rafique 045\| |
| Course / section | CS216L |
| Submission date | 17-12-2026 |

*Submitted by the Purhne Walay™*

## 1. Problem Statement

Designing and customizing a modular 3D rifle model can involve several separate tasks, including generating components, keeping connected parts properly aligned, checking component requirements, managing saved designs, and preparing models for use in other 3D applications. Handling these tasks manually can be time-consuming, and changes to one component may require further adjustments to the rest of the model. There is a need for a simple desktop workbench that brings these activities together in one offline application. CustomX aims to address this need by providing seed-based component generation, rule-based fitting, interactive 3D customization, local design management, and model export. The project will also apply and demonstrate core data structures and algorithms through the internal organization and management of the application.

## 2. Project Overview

CustomX is an offline desktop application for generating and customizing fictional modular rifles. It is intended as a lightweight workbench for users who want to create different rifle designs, inspect their components in 3D, save useful configurations, and export the resulting models for use in other 3D tools.

The application will generate rifle components from dimensions rather than relying on imported weapon models. A user can enter a text seed to generate a complete rifle or an individual component. The same seed will produce the same result, making generated designs repeatable. Components will be fitted and positioned automatically so that connected parts align correctly.

The project is a customization and asset-generation tool, not a playable game. It will not include combat, ballistics, physics simulation, AI opponents, networking, or user accounts.

## 3. Project Objectives

- Develop an offline desktop application using C++17 and raylib.
- Generate repeatable fictional rifle designs and individual parts from user-provided seeds.
- Represent the rifle and its components using manually implemented data structures.
- Allow users to equip, replace, remove, recolor, and inspect components.
- Automatically fit connected components and provide assembled and exploded viewing modes.
- Save and manage parts and complete rifle configurations using local CSV files.
- Export complete models and individual components in common 3D formats.
- Verify the core logic independently through a console-based test program.
- Prepare the SRE documentation, UML diagrams, traceability matrix, and test cases.

## 4. Main Features and User Workflow

1. Generate a rifle: The user enters a text seed and generates a complete rifle. If the seed field is empty, the application creates and displays a random seed.
2. Generate an individual part: The user selects a component type and generates a replacement for that slot without changing the other components.
3. Customize components: The user selects a component, browses compatible saved parts, equips or swaps a part, removes optional parts, or changes its colour.
4. Fit and inspect: After a component change, the system adjusts dimensions and positions to keep connected parts aligned. The user can orbit, zoom, pan, reset the camera, or switch to Exploded View.
5. Manage saved items: The user can save complete rifles and individual parts, browse the library, search and sort entries, load saved items, and delete them.
6. Compare designs: The user selects two saved rifles and views them side by side. Each view has independent camera controls and a component list.
7. Export models: The user exports a complete rifle or an individual component as a GLB file. OBJ with an accompanying MTL file is also planned.

## 5. Rifle Components

The system will use ten component types. Each type has one slot in the weapon structure. Five components are required for a valid base rifle, while the remaining five are optional.

| Required components | Optional components |
| :--- | :--- |
| Receiver | Stock |
| Barrel | Muzzle device |
| Magazine | Optic |
| Trigger | Handguard |
| Grip | Foregrip |

The system will enforce component dependencies. For example, a Foregrip requires a Handguard, while a Muzzle device requires a Barrel. The application will refuse an invalid operation and explain which prerequisite is missing.

## 6. Project Modules

| Module | Responsibilities |
| :--- | :--- |
| Generation module | Accepts seed text, creates repeatable random values, and generates complete rifles or individual parts. |
| Weapon structure module | Maintains the component hierarchy and provides operations to insert, remove, search, and traverse parts. |
| Part catalogue module | Stores saved parts, finds parts by ID, and supplies compatible parts for the selected slot. |
| Fit and geometry module | Checks component dependencies, adjusts dimensions, calculates mount positions, and creates component geometry. |
| Customization and history module | Handles equip, swap, remove, recolour, Clear All, Undo, and Redo operations. |
| 3D viewport and interface module | Displays the workbench, component selection, camera controls, assembled view, and Exploded View. |
| Library and comparison module | Lists, searches, sorts, loads, deletes, and compares saved rifles and parts. |
| CSV storage module | Reads, validates, and writes part, rifle, and configuration data in CSV files. |
| Export module | Writes generated geometry to GLB and OBJ/MTL files. |
| Testing module | Runs core and storage tests without opening the graphical application. |

## 7. Data Structures and Algorithms (DSA CCP)

The main data structures will be implemented manually in C++ rather than replaced with standard library containers. They will form part of the actual application logic and will also be tested separately.

| Data structure / algorithm | Use in the project |
| :--- | :--- |
| N-ary Tree | Represents the rifle and its component hierarchy. It supports traversal, component lookup, insertion, and removal. |
| AVL Tree | Indexes saved parts by their unique part IDs. It supports efficient search, insertion, deletion, and sorted catalogue traversal. |
| Two Stacks | Maintain separate Undo and Redo histories. Each edit is stored as a command so it can be reversed or reapplied. Each history is limited to 50 commands. |
| Doubly Linked List | Maintains saved rifle configurations and supports moving to the next or previous saved rifle. |
| Insertion Sort | Sorts saved parts and rifles by selected fields such as name or component type. AVL in-order traversal provides ID order. |

The core engine will remain independent of raylib. This will allow the group to test tree operations, catalogue queries, fitting rules, history operations, and file handling through a console test harness.

## 8. Software Architecture

The application will be organized into separate layers so that the graphical interface does not control the internal data structures directly.

| Layer | Main contents |
| :--- | :--- |
| Core engine | Weapon tree, AVL catalogue, history stacks, saved-rifle list, generation, fitting, geometry, and sorting. |
| Storage and export | CSV reading and writing, validation, logging, GLB export, and OBJ/MTL export. |
| Presentation | raylib window, raygui controls, screen navigation, 3D viewport, camera controls, and interface theme. |

The presentation layer sends user actions to the core engine and displays the resulting state. The storage layer handles local files. The core engine will not include raylib or raygui headers, allowing it to compile and run without the graphical application.

## 9. Software, Tools and Technologies

| Tool / technology | Planned use |
| :--- | :--- |
| C++17 | Main programming language for the application and core logic. |
| raylib 5.x | Window management, input handling, 2D and 3D rendering. |
| raymath | Vector, matrix, and transform calculations for component positioning. |
| raygui 4.x | Standard interface controls such as buttons, text boxes, lists, and colour picker. |
| GCC / MSYS2 UCRT64 | Compiling the project using C++17. |
| build.bat | Build script for the application and console test program. |
| CSV files | Local storage for saved parts, rifles, component ranges, and compatibility rules. |
| Blender 3.x or later | Opening and checking exported 3D models; not required to run CustomX. |
| Git and GitHub | Source-code version control and project collaboration. |

The project will use a single g++ build command per target through the build script. CMake and SQLite are not part of the current SRS baseline.

## 10. Data Storage and Export

CustomX will use human-readable CSV files stored locally in the application folder. The main files will include parts.csv for saved components, guns.csv for saved rifles, and gun_parts.csv for the relationship between rifles and their components. Additional configuration files will define component dimension ranges and compatibility rules.

CSV data will be checked when loaded. Invalid rows will be skipped and recorded in the application log. Where a component record is missing or invalid, the system will use a placeholder component instead of crashing. Data will be written safely so that saved configurations remain available after the application is closed and opened again.

The export module will generate GLB files following the glTF 2.0 format. OBJ files with matching MTL material files are also included in the planned scope. Exported component colours and positions should be preserved so that the models can be opened in Blender or another compatible 3D tool.

## 11. Software Requirements Engineering (SRE)

The same CustomX application will be used as the subject of the SRE project. The group will prepare requirements and design documents that describe the intended behaviour of the system and provide a basis for checking the implementation.

- Problem statement, project scope, objectives, and stakeholder identification.
- Software Requirements Specification (SRS) with functional and non-functional requirements.
- MoSCoW prioritization of requirements.
- Use-case, class, activity, sequence, state, and deployment diagrams as appropriate.
- Requirements Traceability Matrix linking requirements to design elements and test cases.
- Verification and validation test cases for the main features and quality requirements.

## 12. Quality Requirements and Testing

The application is intended to work fully offline. It should provide clear feedback when an action is blocked or a file operation fails, and it should handle missing or malformed CSV data without crashing.

| Area | Planned verification |
| :--- | :--- |
| Generation | Generate twice with the same seed and confirm that the resulting component dimensions and colours match. |
| Data structures | Test tree operations, AVL balancing, stack limits, linked-list operations, and sorting results. |
| Compatibility and fitting | Test missing prerequisites, connector alignment, dimension constraints, and component overlap. |
| Undo and Redo | Test normal history operations, the 50-command limit, and behaviour after a new edit. |
| CSV persistence | Save and reload parts and rifles; test empty files, malformed rows, and quoted text. |
| 3D interaction | Check camera orbit, zoom, reset, Exploded View, and return to the assembled layout. |
| Export | Open exported GLB and OBJ files in Blender and verify their components and materials. |
| Performance | Check the specified interaction and processing targets, including 60 FPS on the target machine. |

A separate console test executable will run the core tests without opening a raylib window. This will make it possible to verify the DSA implementation before the graphical interface is complete.

## 13. Project Scope and Limitations

### Included in the semester version

- Generation of complete fictional rifles and individual components from seeds.
- Ten component types with required-part and optional-part rules.
- Component customization, fitting, recolouring, and compatibility checks.
- Interactive 3D viewing with assembled and Exploded View modes.
- Undo and Redo, with a maximum history of 50 commands.
- Saving, loading, searching, sorting, deleting, and comparing saved items.
- CSV persistence and GLB export, with OBJ/MTL export also planned.
- Manual implementation and testing of the required data structures.

### Not Included in the semester version

- Playable first-person shooter gameplay or combat.
- Weapon performance statistics, ballistics, or physics simulation.
- AI opponents or multiplayer features.
- Online accounts, networking, or cloud storage.
- Importing external 3D models into the application.
- SQLite or another database system.
- Graph-based compatibility rules, cosmetic skins, and JSON import/export.

## 14. Development Plan

| Phase | Main Work |
| :--- | :--- |
| Phase 1: Core DSA | Implement and test the N-ary tree, AVL tree, dual stacks, doubly linked list, sorting, and core operations. |
| Phase 2: Generation and fitting | Implement seeded generation, component rules, dimension fitting, positioning, and geometry creation. |
| Phase 3: Storage and export | Implement CSV validation and persistence, logging, and model export. |
| Phase 4: Desktop interface | Build the raylib workbench, component controls, 3D viewport, camera controls, and library screens. |
| Phase 5: Integration and testing | Connect the modules, run the console and application tests, fix issues, and verify exported files. |
| Phase 6: SRE documentation | Complete the SRS, UML diagrams, traceability matrix, and test documentation. |

## 15. Expected Outcome

The expected result is a working offline desktop workbench in which users can generate fictional rifle designs, customize and inspect their components, save and compare configurations, and export 3D models. The project will also demonstrate the practical use of manually implemented data structures and algorithms and provide the documentation and test evidence required for the SRE component.

## 16. Reference

GitHub project and Software Requirements Specification:

- https://github.com/the-real-thunderlol/customx-claude
- http://github.com/the-real-thunderlol/customx

The proposal is based on the current CustomX SRS in the repository. Final implementation details will follow the approved project requirements and any instructions given by the course instructors.
