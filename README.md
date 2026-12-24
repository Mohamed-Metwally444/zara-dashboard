# Zara Dashboard — Power BI

A Power BI dashboard project.

## Project structure

```text
Zara-PowerBI-Dashboard/
├── dashboard/
│   └── zara_dashboard.pbix
├── docs/
│   └── (add dashboard screenshots here)
├── README.md
└── .gitignore
```

## Open the dashboard

1. Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Open `dashboard/zara_dashboard.pbix`.
3. If Power BI requests the original data source, configure its local path or connection.
4. Refresh the report after confirming that the source is available.

## Dataset

The original dataset is intentionally not included in this repository.

## Suggested Git workflow

```bash
git init
git branch -M main
git add .
git commit -m "feat: add Zara Power BI dashboard"
git remote add origin YOUR_REPOSITORY_URL
git push -u origin main
```

## Notes

- Do not commit confidential, private, or personally identifiable data.
- Do not commit credentials, access tokens, or private connection details.
- Add screenshots to `docs/` for a quick dashboard preview.
