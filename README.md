```mermaid
flowchart TD
    A[Define geometry, fluid & boundary conditions] --> B[Choose regime: laminar vs. turbulent]
    B --> C[Set up solver / conservation equations]
    C --> D[Run simulation or calculate flow]
    D --> E{Converged & physically sound?}
    E -- No --> F[Refine mesh, timestep or boundary setup]
    F --> D
    E -- Yes --> G[Inspect velocity, pressure & vortices]
    G --> H[Analyze forces, drag or stability]
```
