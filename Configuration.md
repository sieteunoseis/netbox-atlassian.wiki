# Configuration

All configuration is done in NetBox's `configuration.py` file under `PLUGINS_CONFIG`.

## Full Configuration Example

```python
PLUGINS_CONFIG = {
    "netbox_atlassian": {
        # ======================
        # Confluence Settings
        # ======================
        "confluence_url": "https://confluence.example.com",
        "confluence_token": "your-personal-access-token",  # PAT (recommended)
        "confluence_username": "",  # Alternative: basic auth
        "confluence_password": "",
        "confluence_verify_ssl": True,

        # ======================
        # Jira Settings
        # ======================
        "jira_url": "https://jira.example.com",
        "jira_token": "your-personal-access-token",  # PAT (recommended)
        "jira_username": "",  # Alternative: basic auth
        "jira_password": "",
        "jira_verify_ssl": True,

        # ======================
        # Search Mode (v0.2.7+)
        # ======================
        # Options: "title_only", "strict", "full_text"
        #
        # title_only - Only searches in titles (Jira summary / Confluence page title)
        #              Most precise, no false positives
        #
        # strict     - Searches all content but only shows results where the search
        #              term is verified in the title/summary (default)
        #              Good balance of coverage and precision
        #
        # full_text  - Shows all results including body-only matches
        #              May include false positives from fuzzy text search
        #
        "jira_search_mode": "strict",
        "confluence_search_mode": "strict",

        # ======================
        # Match Mode (v0.2.7+)
        # ======================
        # Options: "exact", "partial"
        #
        # exact   - Requires whole word match (default)
        #           "ABC123" will NOT match "ABC1234" or "XABC123"
        #
        # partial - Allows substring match
        #           "ABC" will match "ABC123", "XABC", etc.
        #
        "match_mode": "exact",

        # ======================
        # Search Fields
        # ======================
        # Which device attributes to search. Searches use OR logic.
        "search_fields": [
            {"name": "Hostname", "attribute": "name", "enabled": True},
            {"name": "Serial", "attribute": "serial", "enabled": True},
            {"name": "Asset Tag", "attribute": "asset_tag", "enabled": False},
            {"name": "Role", "attribute": "role.name", "enabled": False},
            {"name": "Primary IP", "attribute": "primary_ip4.address", "enabled": False},
        ],

        # Endpoint search fields (for netbox-endpoints plugin integration)
        "endpoint_search_fields": [
            {"name": "Name", "attribute": "name", "enabled": True},
            {"name": "MAC Address", "attribute": "mac_address", "enabled": True},
            {"name": "Serial", "attribute": "serial", "enabled": True},
            {"name": "Asset Tag", "attribute": "asset_tag", "enabled": False},
        ],

        # ======================
        # Result Limits
        # ======================
        "jira_max_results": 10,
        "confluence_max_results": 10,

        # ======================
        # Filters
        # ======================
        # Limit Jira search to specific projects (empty = all)
        "jira_projects": [],  # e.g., ["PROJ1", "PROJ2"]

        # Limit Jira search to specific issue types (empty = all)
        "jira_issue_types": [],  # e.g., ["Bug", "Task"]

        # Limit Confluence search to specific spaces (empty = all)
        "confluence_spaces": [],  # e.g., ["IT", "DOCS"]

        # Limit tab visibility to specific device manufacturers (empty = all)
        "device_types": [],  # e.g., ["cisco", "juniper"]

        # ======================
        # General Settings
        # ======================
        "timeout": 30,  # API timeout in seconds
        "cache_timeout": 300,  # Cache results for 5 minutes

        # Enable legacy SSL for older servers (OHSU wiki requires this)
        "enable_legacy_ssl": False,
    },
}
```

## Minimal Configuration

The simplest configuration for Confluence-only:

```python
PLUGINS_CONFIG = {
    "netbox_atlassian": {
        "confluence_url": "https://confluence.example.com",
        "confluence_token": "your-personal-access-token",
    },
}
```

## Search Mode Examples

### Title Only (Most Precise)

Only finds pages/issues where your search term is in the title:

```python
"confluence_search_mode": "title_only",
"jira_search_mode": "title_only",
```

### Strict (Default - Recommended)

Searches all content but verifies match in title before showing:

```python
"confluence_search_mode": "strict",
"jira_search_mode": "strict",
```

### Full Text (Original Behavior)

Shows all matches including body-only (may have false positives):

```python
"confluence_search_mode": "full_text",
"jira_search_mode": "full_text",
```

## Match Mode Examples

### Exact (Default)

Requires whole word boundaries - prevents partial matches:

```python
"match_mode": "exact",
```

With exact mode:
- Search term `ABC123` matches `ABC123`
- Search term `ABC123` does NOT match `ABC1234` or `XABC123`

### Partial

Allows substring matching:

```python
"match_mode": "partial",
```

With partial mode:
- Search term `ABC` matches `ABC`, `ABC123`, `XABC`, etc.

## Authentication Options

### Personal Access Token (Recommended)

```python
"confluence_token": "your-token-here",
"jira_token": "your-token-here",
```

### Basic Auth (Fallback)

```python
"confluence_username": "user@example.com",
"confluence_password": "password-or-api-token",
```

## Legacy SSL Support

For older Confluence/Jira servers that require legacy TLS renegotiation:

```python
"enable_legacy_ssl": True,
```

## Related Pages

- [Search Fields](Search-Fields) - Custom search field configuration
- [Troubleshooting](Troubleshooting) - Common issues and solutions
