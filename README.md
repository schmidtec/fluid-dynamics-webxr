```mermaid
flowchart TD
    A[Prototype single-file .html / WebXR / tool] --> B[Test locally in browser]
    B --> C{Works as expected?}
    C -- No --> D[Iterate & tweak code]
    D --> B
    C -- Yes --> E[Save as index.html at repo root]
    E --> F[Commit & push to GitHub main branch]
    F --> G[GitHub Pages builds & deploys]
    G --> H[Live at schmidtec.github.io/repo-name/]
```
