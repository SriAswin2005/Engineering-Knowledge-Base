# Library-Management-System

Track library inventory, issue status and card assignment.

**A · Little or no familiarity** · AI involvement confirmed. Exact contribution split unknown.

[Public repository](https://github.com/SriAswin2005/Library-Management-System) · Desktop software · Implementation present · Static review · 2026-12-13

[main @ 77efdbe92f](https://github.com/SriAswin2005/Library-Management-System/tree/77efdbe92f2b52847aac2ca36a320f148a6868f0) · 2 commits · 2025-07-06 to 2025-07-06

Related records include [Library-Managment-system](../Library-Managment-system/README.md). See the [relationship assessment](../../PROJECT_RELATIONSHIPS.md).

main.py creates a Library table keyed by book ID with name, author, status and card fields. The Tkinter form drives add_record, view_record, update_record and remove_record. change_availability links issuing and returns to the card field. display_records repopulates the view. A single current-state row does not establish a loan history.

Run `python main.py` in a disposable working directory with a graphical session and Tk installed. Test duplicate IDs, issuing a book twice and clearing the card on return. The delete_inventory action can affect the entire local inventory.


## Source guide

- [README.md](https://github.com/SriAswin2005/Library-Management-System/blob/77efdbe92f2b52847aac2ca36a320f148a6868f0/README.md)
- [main.py](https://github.com/SriAswin2005/Library-Management-System/blob/77efdbe92f2b52847aac2ca36a320f148a6868f0/main.py)

2 of 2 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
