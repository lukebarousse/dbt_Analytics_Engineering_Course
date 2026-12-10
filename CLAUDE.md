# CLAUDE.md

## Published warehouse: `job_postings` is a table on purpose

The root workflow `.github/workflows/dbt_build.yml` has one extra step after `dbt build`.
It copies the `job_postings` view into a table inside `project_1/data/prod.duckdb`, then
uploads the file to the `warehouse` release. A view stores only its SQL
(`read_parquet('../data/raw/...')`), which fails off the build machine. The table lets
`ATTACH 'https://lukeb.co/dbt-warehouse'` query all 4 tables remotely.

- The model keeps `config(materialized="view")`, and the student copy
  `project_1/.github/workflows/dbt_build.yml` has no extra step. The lessons build it as
  a view. Never "fix" the root workflow to match the student copy, and never change the
  model to a table.
- Keep `duckdb` pinned in that step: a newer major version can change the file format
  that students attach to.
- A student's own published warehouse still has the view, so remote `job_postings`
  queries fail there. Remote-query demos use the tables only.
