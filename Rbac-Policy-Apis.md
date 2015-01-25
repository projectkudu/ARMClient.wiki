- Listing all authorization resource types
```
ARMClient.exe get /subscriptions/{sub}/providers/Microsoft.Authorization?api-version=2014-04-01
```

- Listing all role definitions (Contributor, Reader, Owner, ...)
```
ARMClient.exe get /subscriptions/{sub}/providers/Microsoft.Authorization/roleDefinitions?api-version=2014-07-01-preview
```

- Listing all role assignments.  This is where each users (principalId) is assigned to role definition id for specific resource scope.
```
ARMClient.exe get /subscriptions/{sub}/providers/Microsoft.Authorization/roleAssignments?api-version=2014-07-01-preview
```

- Listing specific role assignment.
```
ARMClient.exe get /subscriptions/{sub}/providers/Microsoft.Authorization/roleAssignments/{name}?api-version=2014-07-01-preview
```

- Add new role assignment.
```
ARMClient.exe put /subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Web/sites/{site}/providers/Microsoft.Authorization/roleAssignments/{name}?api-version=2014-07-01-preview @roleAssignment.json
```
roleAssignment.json sample:
```json
{
  "properties": {
    "roleDefinitionId": "/subscriptions/{sub}/providers/Microsoft.Authorization/roleDefinitions/{id}",
    "principalId": "{oid}"
  }
}
```

- Remove role assignment.
```
ARMClient.exe delete /subscriptions/{sub}/providers/Microsoft.Authorization/roleAssignments/{name}?api-version=2014-07-01-preview
```
