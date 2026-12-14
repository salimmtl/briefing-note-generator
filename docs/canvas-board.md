# Briefing Board (canvas app)

A read-only canvas app over the same Dataverse tables, as another way to view the briefings:

| Screen | What it shows |
|---|---|
| **Board** | Requests by stage (In progress, Needs info, In review, Approved, Delivered), with priority, status, overdue dates in red and Needs Attention cards highlighted |
| **List** | Search, status and template filters, and "Overdue only" |
| **Detail** | Key message, draft, verification notes, open questions, sources, activity timeline, and PDF and SharePoint links |
| **Overview** | KPI tiles, counts by status and by template, and recent activity |

The source in `canvas-board/` loads sample data. To use your briefings, replace the body of `LoadBriefings()` (in
`App.Formulas`) with the version in [canvas-board-dataverse-loader.md](canvas-board-dataverse-loader.md).

## Add it to your environment

1. In make.powerapps.com, open **Solutions → Briefing Note Generator → New → App → Canvas app**, name it
   **Briefing Board**, format **Tablet**.
2. In Studio, go to **Data → Add data → Dataverse** and add **Briefing Requests**, **Source Documents** and
   **Briefing Activities**.
3. Paste each screen from `canvas-board/` with **Tree view → Paste YAML**, and put the app formulas and `OnStart`
   from `App.pa.yaml` (using the Dataverse loader) on the **App** object.
4. **Save** and **Publish**, then share the app with the Briefing roles.
