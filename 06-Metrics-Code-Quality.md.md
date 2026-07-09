# Metrics and Code Quality

Code quality is not subjective at EsponJÁ. We use the `metrics/` folder to host automatically generated reports that actively monitor our technical debt.

## What We Monitor

Our reports (`metrics_comparison.csv` and `metrics_report.txt`) cover the following indicators:

1.  **Maintainability Index (MI):** Measures how "easy" it is to maintain the code. Higher values (usually above 65) indicate readable and well-structured code.
2.  **Halstead Metrics (Volume, Difficulty, and Effort):** Calculates complexity based on the vocabulary used in the code (operators and operands). Reductions in these metrics indicate the code requires less cognitive load from the developer to be fully understood.
3.  **Cyclomatic Complexity (CC):** Measures the number of independent paths the code can take (how many `if`, `for`, and `while` statements exist).
4.  **Pylint Score:** Our official score for adherence to PEP-8 and standard Python coding conventions.

## Refactoring Impact (Return on Investment)

The history of our metrics proves that refactoring to the SOLID architecture was a resounding success for our engineering team:

*   **Less Effort, More Clarity:** Halstead Volume dropped from ~267 to ~200, and Cognitive Effort was significantly reduced (a drop of over 10%). The overall difficulty of the project plummeted.
*   **Maintainability Improvement:** The *Maintainability Index* jumped from the 60s to ~67 (a highly healthy tier).
*   **Justified Increase in Lines of Code:** Although the total lines of code (`loc`) grew substantially, this increase was purely due to the injection of a robust test suite and the new modular boilerplate structure. As the metrics prove, the codebase became much *larger*, but significantly *simpler and cleaner* to read.