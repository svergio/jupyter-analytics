# jupyter-analytics

Thin JupyterLab image for local analytics agents (Cursor / LibreChat).

Base: `quay.io/jupyter/scipy-notebook` plus DuckDB, jupysql, seaborn, plotly, pyarrow.

Runtime compose lives in `local-llm-agent/deploy/jupyter` (sibling orchestrator). Shared volume `work/` holds `analytics.duckdb` used by both the Lab kernel and the colocated DuckDB MCP worker.

```bash
docker build -t jupyter-analytics-local:dev .
```
