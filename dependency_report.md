# Dependency Analysis Report

## System Overview

This report analyzes a legacy Qt/C++ accounting application as part of the research project titled *Modernizing Legacy Systems in Libya Using AI Tools*. The prototype applies static analysis techniques to identify relationships between source files and modules before modernization work begins.

The analyzed codebase contains **42** source interface and implementation files and **30** extracted dependency observations. The dependency graph contains **26** unique directed file-to-file relationships.

## Dependency Analysis

The graph represents files as nodes and dependencies as directed edges. Header include relationships are treated as strong evidence because they are explicit compile-time dependencies. Class usage and function calls are treated as supplementary heuristic evidence.

| Dependency Type | Count |
| --- | ---: |
| class_usage | 1 |
| include | 6 |
| module_pair | 23 |

## Most Connected Components

Highly connected files are important modernization candidates because they often coordinate user interface behavior, shared data structures, or business rules.

| File | Incoming | Outgoing | Total |
| --- | ---: | ---: | ---: |
| `src/mainwindow.h` | 2 | 1 | 3 |
| `src/acchartfrm.h` | 1 | 1 | 2 |
| `src/classifications.h` | 1 | 1 | 2 |
| `src/costcenterfrm.h` | 1 | 1 | 2 |
| `src/costcenterui.h` | 1 | 1 | 2 |

## Modernization Opportunities

The following files show the highest outgoing coupling and should be reviewed before refactoring or migration. Reducing unnecessary dependencies around these files can improve maintainability and make phased modernization safer.

| File | Outgoing Dependencies |
| --- | ---: |
| `src/acchart.cpp` | 1 |
| `src/acchartfrm.cpp` | 1 |
| `src/acchartfrm.h` | 1 |
| `src/branchcode.cpp` | 1 |
| `src/classificationcode.cpp` | 1 |

## AI Observations

- The most connected files should be treated as architectural hotspots because changes to them may affect many other modules.
- Header include dependencies indicate compile-time coupling; these areas are candidates for interface cleanup during modernization.
- UI-related files should be separated from business rules where possible to support migration toward service-oriented or web-based architectures.
- No dependency cycles were detected in the limited static graph, which suggests clearer refactoring boundaries.
- Multiple weakly connected components may represent separate functional areas that can be modernized in phases.

## Conclusion

The generated dependency graph provides an evidence-based overview of the legacy Qt/C++ accounting system. This supports modernization planning by identifying central modules, coupling risks, and possible refactoring boundaries before any architectural migration is attempted.
