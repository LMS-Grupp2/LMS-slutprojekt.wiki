### Replace hardcoded values with ActivityType and UserRoles tables

**Area:**  
`Entity Framework / Database`

**Priority:**  
Medium

**Problem:**  
Activity types and user roles are currently hardcoded.

**Why refactor:**  
Move these values to the database so they are easier to maintain and extend without changing application code.

**Proposed change:**  
- Create `ActivityType` and `UserRole` entities/classes.
- Add corresponding database tables.
- Replace hardcoded activity types and user roles with database references.
- Add the required Entity Framework migration.
- Update existing code to use the new entities.

**Scope:**  
- Entity models
- `DbContext`
- EF migrations
- Existing hardcoded activity types
- Existing hardcoded user roles
- Related services/queries

**Risk:**  
Medium

**Estimated effort:**  
S / M

**Dependencies:**  
Review existing database relationships and current usage of hardcoded values.

**Sprint:**  
Backlog

**Status:**  
Planned

**Notes:**  
Existing functionality and values should remain unchanged after the migration.