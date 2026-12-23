# Honda Sales Reports: From Email to AI Summary

An n8n automation that reads sales files from email, loads them into MySQL, and sends a short summary written by an AI model. A Power BI dashboard shows the details.

**[Open the live dashboard](https://app.powerbi.com/view?r=eyJrIjoiYWQ4MDgwYmYtMmUzOC00YzJjLThiMWYtNDY4OThlOWExOTgxIiwidCI6ImNjMmRjNWY0LWMwYzgtNGNiZS05NGUzLWRiMDNmYjEwYTVhMiJ9)** (the first load can take up to a minute)

> The data is simulated. It copies the format of dealer sales files. Each sample file has 1,500 sales.

## The problem

Dealers send sales files by email. Someone must open each file, clean it, and write a report. This takes time and causes mistakes.

## How it works

```mermaid
flowchart LR
    A["Email with a CSV file"] --> B["n8n reads and cleans the rows"]
    B --> C["MySQL: insert or update by Order_ID"]
    C --> D["Audit log"]
    B --> E["Total sales and units"]
    E --> F["Llama 3.3 writes a summary"]
    F --> G["Summary email"]
    C --> H["Power BI dashboard"]
```

- **Safe to run again:** rows are matched on `Order_ID`, so the same file does not create duplicates.
- **Audit log:** each run writes the file name, row count, status, and time.
- **The AI does not calculate:** n8n calculates the totals first. The model only writes the text.
- **One-click email:** a DAX measure builds a ready email for a dealer from the dashboard.

![n8n workflow](Documentation/n8n_workflow.png)
![Power BI dashboard](Documentation/2.png)

## Tools

n8n, MySQL, Groq API (Llama 3.3), Power BI, DAX

## How to run it

1. Create a MySQL database with two tables:
   - `sales_data`: the same columns as `Raw_Data/Honda All Dataset.csv`, with `Order_ID` as the primary key.
   - `etl_process_logs`: `file_name`, `rows_processed`, `status`, `process_date`.
2. Import `N8N Workflow/N8N Workflow.json` into n8n.
3. Add your own Gmail, MySQL, SMTP, and Groq credentials. Never commit them to GitHub.
4. Send yourself an email with the subject `Honda Sales Data` and attach a CSV file from `Raw_Data`.
5. Open `Dashboard/Honda PPT.pbix` in Power BI Desktop, connect it to your database, and click **Refresh**.

**Author:** Shehab El-Batanouny · [LinkedIn](https://www.linkedin.com/in/shehapelbatanouny)
