# Week 6 companions: the same steps, the Databricks way

Given notebooks that do, with Databricks' own tools, what a day's exercises did by hand or through the course's given functions. Each is reference to compare syntax and learn the API. Nothing in them is graded: no exercise's check, no debrief question and no part of Friday's challenge reads them. They change no exercise, table or index.

| Notebook | Day | Native tools shown, beside the exercise step |
|---|---|---|
| `day-03-the-databricks-way.ipynb` | Wednesday | `SHOW GRANTS` beside exercise 1's access test; `vector_search()` in SQL beside its Python search; the guidance record read with SQL and `DESCRIBE HISTORY` beside exercise 3's row |
| `day-04-the-databricks-way.ipynb` | Thursday | `mlflow.genai.evaluate` with the `Correctness` and `Guidelines` judges beside exercise 1's marks by hand; the index's own status (`indexed_row_count`, `detailed_state`) beside exercise 2's copy A; `mlflow.search_runs` beside exercise 3's comparison |

Open one in your Git folder of the course, after pulling, and run its cells in order. A cell that prints `Not available yet:` gives the reason after it: most often it is waiting for a table or index that the course makes on the day, and sometimes the compute cannot run that command.

Why these exist: the program owner of Task Order 6, 2026-12-15: "Anywhere there's a Databricks native way of doing things should at least have some companion code written and provided to complement doing things by hand, so syntax can be compared and the API can be learned."
