Stand-up meetings will take place on **Sundays at 11:00 and Tuesdays at 18:30 in CM 1121** at EPFL.

For communication, we will use Discord, and for each sprint we will form small sub-teams to simplify collaboration and make conflict management easier.

## Protocol for Handling Complex Merges & Potential Conflicts

1. **Prevention First**
   * Before starting a feature/branch, sync with `main` or the sprint base branch.
   * Clearly name branches and keep them short-lived.
2. **Conflict Detected**
   * If a merge conflict arises, **do not push half-resolved code**.
   * The developer resolving the conflict posts a short note on Discord:
     * Branches involved
     * Type of conflict (file overlap, logic conflict, dependency mismatch)
     * Estimated complexity (low/medium/high)
3. **Resolution Attempt**
   * If **low complexity**, the developer resolving the merge documents the resolution in the commit message (e.g., “resolved UI text overlap in `Navbar.kt`”).
   * If **medium/high complexity**, ping the relevant sub-team (tag in Discord) for a short sync (max 15 min) to agree on resolution.
6. **Retrospective Check**
   * During sprint review, quickly reflect on whether conflicts were handled smoothly and update the protocol if needed.