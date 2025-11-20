# Supabase Monorepo Example

Sharing code between frontend apps and EdgeFunctions

#### Generating shared Database types

Run this command after updating your database

```bash
supabase gen types --local --lang typescript > packages/shared/types/database.ts
```
