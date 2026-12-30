## Application architecture decisions

- When implementing authentication, create owner-only profiles linked to auth users with cascading deletion and automatic signup creation; keep authorization roles separate from profiles to prevent privilege escalation.
- Use transactional Postgres functions for sales, stock changes, and purchase receipt so related records stay consistent and cannot be partially saved.
- Use the configured AI gateway inside the app for forecasting assistance and reviewed invoice extraction; all extracted changes require explicit confirmation.
