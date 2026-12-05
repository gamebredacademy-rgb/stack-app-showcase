# Stack App: architecture (high level)

Offline-first. The device holds the money logic and the data. Sync and bank connections are optional layers that sit behind it.

```mermaid
flowchart LR
    U[Phone or web app<br/>Expo and React Native] --> E[Money engine<br/>pure TypeScript, integer cents]
    I[Bank statement import<br/>CSV, OFX, QIF] --> E
    E --> L[(On-device storage)]
    E --> X[Accountant export<br/>financial year, in review]
    E --> B[Backup and restore<br/>versioned, encryption in review]
    U -. optional .-> S[Optional sync<br/>Postgres, Auth, row-level security]
    U -. in review .-> C[Consent screen<br/>Consumer Data Right]
    C -.-> P[Server-side proxy<br/>holds the secrets]
    P -.-> K[Open banking aggregator<br/>staging only]
```

Solid lines are on the main branch. Dashed lines are optional or in review. Nothing connects to a real bank today.

## Key design points
- **Money in integer cents.** No floating-point money anywhere in the engine.
- **Secrets never reach the app.** Aggregator credentials live only in the server-side proxy.
- **Row-level security on every user table**, with an automated audit (in review).
- **Offline by default.** The app works fully with no server keys.
- **Not tax advice.** Accountant export tags are candidates only and say so.

Sources: private product README, architecture and roadmap docs, and three open pull request descriptions, read 5 December 2026. This diagram follows the commits and pull requests.
