# DBA Mini-Project – <Group ID> – <Project title>

Databases (DBA) · Ing 1 AI & SS · ENSTA Algiers · 2026–2027

## Group

| Role | Name (LAST NAME First name) | GitHub ID |
|---|---|---|
| Leader – requirements and EER diagram | | |
| Relational schema and normalization | | |
| SQL script (tables, constraints, data, views) | | |
| Relational algebra and SQL queries | | |
| Transaction and report (group of 5) | | |

**Option:** A / B / C  **Project or subject:** …

## Content of the repository

| Folder / file | Content | Chapter |
|---|---|---|
| `diagrams/` | EER diagram (PNG or PDF) | Ch. 1 |
| `report/` | `report.pdf`, the final report | Ch. 1–5 |
| `sql/schema.sql` | CREATE TABLE, constraints, indexes, views | Ch. 2, 3, 5 |
| `sql/data.sql` | Test data | Ch. 5 |
| `sql/queries.sql` | 10 queries + 1 transaction | Ch. 3, 4, 5 |

## How to run (PostgreSQL)

```sql
CREATE DATABASE dba_project;
\c dba_project
\i sql/schema.sql
\i sql/data.sql
\i sql/queries.sql
```

## Progress

- [ ] Requirements and EER diagram
- [ ] Relational schema, FDs, 3NF
- [ ] schema.sql runs on an empty database
- [ ] data.sql (at least 10 rows in the main tables)
- [ ] 5 queries in relational algebra
- [ ] 10 SQL queries + transaction
- [ ] Final report submitted on Classroom
