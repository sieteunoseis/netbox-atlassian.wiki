Welcome to the NetBox Atlassian Plugin documentation!

This plugin displays [Jira](https://www.atlassian.com/software/jira) issues and [Confluence](https://www.atlassian.com/software/confluence) pages directly in [NetBox](https://netbox.dev/) Device and VirtualMachine detail pages, providing quick access to related documentation and tickets without leaving NetBox.

## Quick Links

- [Installation](Installation)
- [Configuration](Configuration)
- [Search Fields](Search-Fields)
- [Permissions](Permissions)
- [Troubleshooting](Troubleshooting)
- [Changelog](https://github.com/sieteunoseis/netbox-atlassian/blob/main/CHANGELOG.md)

## Features

### Atlassian Tab
- **Device Integration**: Adds an "Atlassian" tab to Device detail pages
- **VM Integration**: Also works on VirtualMachine detail pages
- **Split View**: Jira issues on the left, Confluence pages on the right

### Jira Integration
- **Issue Search**: Finds Jira issues mentioning device attributes
- **Issue Details**: Shows key, summary, status, and type
- **Status Badges**: Color-coded by status category (done, in progress, to do)
- **Direct Links**: Click to open issue in Jira

### Confluence Integration
- **Page Search**: Finds Confluence pages mentioning device attributes
- **Page Details**: Shows title, space, and breadcrumb path
- **Author Info**: Displays who last modified the page
- **Direct Links**: Click to open page in Confluence

### Smart Search
- **OR Logic**: Searches by hostname OR serial OR IP (any enabled field)
- **Configurable Fields**: Enable/disable which device attributes to search
- **Custom Fields**: Support for searching device custom fields
- **Visual Feedback**: Shows which terms are being searched

### Authentication
- **Jira**: Username/password or API token (basic auth)
- **Confluence PAT**: Personal Access Token support (recommended)
- **Confluence Basic**: Username/password fallback
- **Legacy SSL**: Support for older servers requiring legacy renegotiation

### Performance
- **Caching**: Reduces API calls with configurable timeout
- **Result Limits**: Control how many results to display
- **Project/Space Filters**: Limit searches to specific areas

## Requirements

| Component | Version |
|-----------|---------|
| NetBox | 4.0+ |
| Python | 3.10+ |
| Jira | Server/Data Center or Cloud |
| Confluence | Server/Data Center or Cloud |

> **Note:** This plugin is developed and tested exclusively on NetBox 4.x. It is **not compatible** with NetBox 3.x due to API and model changes.

## Quick Start

1. Install the plugin:
   ```bash
   pip install netbox-atlassian
   ```

2. Add to NetBox configuration:
   ```python
   PLUGINS = ['netbox_atlassian']

   PLUGINS_CONFIG = {
       'netbox_atlassian': {
           'confluence_url': 'https://confluence.example.com',
           'confluence_token': 'your-personal-access-token',
       }
   }
   ```

3. Restart NetBox

4. Navigate to any Device or VM and click the **Atlassian** tab

## Screenshots

### Device Tab
The Atlassian tab shows a split view with Jira issues on the left and Confluence pages on the right. Search terms are displayed at the top showing what the plugin searched for.

### Settings Page
View current configuration and test connections to Jira and Confluence APIs.

## Personal Access Token (PAT) Setup

For Confluence Server/Data Center:

1. Log into Confluence
2. Click your profile icon → **Settings**
3. Go to **Personal Access Tokens**
4. Click **Create token**
5. Give it a name and set expiration
6. Copy the token and add to your config

## Support

- **Issues**: [GitHub Issues](https://github.com/sieteunoseis/netbox-atlassian/issues)
- **Discussions**: [GitHub Discussions](https://github.com/sieteunoseis/netbox-atlassian/discussions)

## Related Plugins

- [netbox-catalyst-center](https://github.com/sieteunoseis/netbox-catalyst-center) - Catalyst Center integration for NetBox
- [netbox-graylog](https://github.com/sieteunoseis/netbox-graylog) - Graylog logs in NetBox
- [netbox-cisco-support](https://github.com/sieteunoseis/netbox-cisco-support) - Cisco Support API integration

## License

This plugin is licensed under the [Apache License 2.0](https://github.com/sieteunoseis/netbox-atlassian/blob/main/LICENSE).
