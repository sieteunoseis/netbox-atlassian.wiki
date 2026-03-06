# Permissions

*Added in v0.3.3*

The settings page is protected by a custom Django permission. Only users with the `configure_atlassian` permission can view the **Configuration** menu item and access the settings page. Plugin data tabs on device/VM pages are unaffected.

## Permission Details

| Permission String | Description |
|-------------------|-------------|
| `netbox_atlassian.configure_atlassian` | Can configure Atlassian plugin settings |

## Access Behavior

| User Type | Settings Page | Atlassian Tab |
|-----------|--------------|--------------|
| Superuser | Full access | Visible |
| User with permission | Full access | Visible |
| Regular user | Hidden (403) | Visible |

## Granting Access

### Option 1: Superuser
Django superusers automatically bypass all permission checks. No explicit permission assignment needed.

### Option 2: Object Permission
Create a NetBox Object Permission at **Admin > Permissions**:

1. **Name**: e.g., "Plugin Settings Access"
2. **Actions**: No specific actions required (permission is checked by string, not CRUD)
3. **Assign to group**: Add users to a group, then assign the permission to that group

## Migration

When upgrading to v0.3.3, run migrations to register the new permission:

```bash
python manage.py migrate netbox_atlassian
```
