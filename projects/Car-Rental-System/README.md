# Car-Rental-System

Track rentals, returns, account records and vehicle state.

**B · Understands the approach** · AI likely involved per account-wide statement. Exact file and team contributions unknown.

[Public repository](https://github.com/SriAswin2005/Car-Rental-System) · Software project · Implementation present · Static review · 2026-12-13

[main @ db4031cd3c](https://github.com/SriAswin2005/Car-Rental-System/tree/db4031cd3caec5432e2f821076d3e478211b7a70) · 1 commits · 2026-08-25 to 2026-08-25

assignment.cpp combines domain classes and persistence. Customer, Employee and Manager derive from User. Car stores identity and condition. Rent and return operations couple vehicle availability to user counters, dues and customer records. Database constructs a mongocxx client and selects the rental database. Review consistency across both records after an interrupted return.

**Security warning.** A connection string in the public source appears to include credentials. Validity was never tested. Rotate any live credential, review access and replace inline configuration before running. No value is reproduced here.

Local syntax checking stopped at a missing bsoncxx header. A C++ compiler plus compatible bsoncxx and mongocxx headers and libraries are required. Use an isolated test database with synthetic accounts. Runtime behavior remains unverified.


## Source guide

- [README.md](https://github.com/SriAswin2005/Car-Rental-System/blob/db4031cd3caec5432e2f821076d3e478211b7a70/README.md)
- [assignment.cpp](https://github.com/SriAswin2005/Car-Rental-System/blob/db4031cd3caec5432e2f821076d3e478211b7a70/assignment.cpp)

2 of 2 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
