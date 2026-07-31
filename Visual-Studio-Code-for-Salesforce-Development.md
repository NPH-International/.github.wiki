# Visual Studio Code for Salesforce Development

## Overview

Visual Studio Code (VS Code) is the recommended development environment for Salesforce projects at NPH International. It provides source control integration, Salesforce CLI support, extensions for metadata management, and a streamlined deployment experience.

This guide explains how to set up VS Code and work with Salesforce projects, including:

- Experience Cloud Sites
- Standard Salesforce metadata
- Flows
- Apex Classes
- Lightning Web Components (LWC)
- Custom Objects
- Permission Sets
- Profiles
- Other Salesforce metadata

---

# Prerequisites

Before getting started, ensure you have the following installed:

- Visual Studio Code
- Git
- Salesforce CLI (sf CLI)
- Node.js (required by some extensions)

---

# Required VS Code Extensions

Install the following extensions from the VS Code Marketplace.

| Extension | Purpose |
|------------|---------|
| Salesforce Extension Pack | Salesforce development tools |
| GitHub Pull Requests and Issues | GitHub integration |
| GitLens | Enhanced Git history |
| XML Tools | XML formatting |
| Prettier | Code formatting (optional) |

---

# Clone the Repository

Clone the project from GitHub.

```bash
git clone https://github.com/NPH-International/<repository>.git
```

Open the project in VS Code.

```
File
└── Open Folder...
```

---

# Authenticate with Salesforce

Open a terminal in VS Code.

Authenticate with the target org.

```bash
sf org login web
```

Follow the browser authentication process.

Verify your connected orgs.

```bash
sf org list
```

---

# Retrieve Metadata

Retrieve the latest metadata from Salesforce.

Example:

```bash
sf project retrieve start
```

Retrieve specific metadata.

Example:

```bash
sf project retrieve start --metadata Flow
```

Retrieve an Experience Cloud site.

```bash
sf project retrieve start --metadata ExperienceBundle
```

Retrieve an Apex class.

```bash
sf project retrieve start --metadata ApexClass
```

---

# Deploy Metadata

Deploy all local changes.

```bash
sf project deploy start
```

Deploy only a specific metadata type.

Example:

```bash
sf project deploy start --metadata Flow
```

Deploy an Experience Cloud site.

```bash
sf project deploy start --metadata ExperienceBundle
```

---

# Working with Experience Cloud

Experience Cloud sites are stored as metadata.

Typical folders include:

```
force-app
└── main
    └── default
        ├── experiences
        ├── navigationMenus
        ├── digitalExperiences
        └── networks
```

When modifying an Experience Cloud site:

1. Retrieve the latest metadata.
2. Make your changes.
3. Preview the changes.
4. Deploy the metadata.
5. Publish the Experience Cloud site if required.

> **Note**
>
> Some Experience Cloud changes require publishing from Salesforce after deployment.

---

# Working with Flows

Flows are stored in:

```
force-app/main/default/flows
```

When editing flows:

- Retrieve the latest version before making changes.
- Avoid overwriting newer versions.
- Activate the flow after deployment if required.

---

# Working with Apex

Apex classes are stored in:

```
force-app/main/default/classes
```

Whenever possible:

- Write unit tests.
- Keep test coverage above Salesforce requirements.
- Deploy classes together with related test classes.

---

# Working with Lightning Web Components

Lightning Web Components are located in:

```
force-app/main/default/lwc
```

Each component contains:

```
componentName
├── component.html
├── component.js
├── component.css
└── component.js-meta.xml
```

---

# Working with Custom Objects

Metadata is stored under:

```
force-app/main/default/objects
```

Examples include:

- Fields
- Validation Rules
- Record Types
- Page Layouts
- Compact Layouts

---

# Source Control Best Practices

Before starting work:

- Pull the latest changes.
- Retrieve metadata from Salesforce.
- Verify your target org.

Before committing:

- Review all changed files.
- Remove unintended metadata changes.
- Test your deployment.
- Update release notes if applicable.

Commit changes using meaningful commit messages.

Example:

```
Added validation for Case creation.
```

---

# Deployment Process

The recommended deployment process is:

1. Pull latest changes from GitHub.
2. Authenticate with Salesforce.
3. Retrieve latest metadata.
4. Implement changes.
5. Test locally.
6. Commit changes.
7. Push to GitHub.
8. Deploy to the target environment.
9. Perform validation.
10. Publish Experience Cloud (if required).

---

# Troubleshooting

## Metadata will not retrieve

Verify:

- You are authenticated.
- The org is reachable.
- The metadata type exists.

---

## Deployment fails

Check:

- Validation errors
- Missing dependencies
- Required permission sets
- Existing metadata conflicts

---

## Authentication expired

Login again.

```bash
sf org login web
```

---

# Useful Salesforce CLI Commands

| Command | Description |
|----------|-------------|
| `sf org list` | List authenticated orgs |
| `sf org login web` | Authenticate with Salesforce |
| `sf project retrieve start` | Retrieve metadata |
| `sf project deploy start` | Deploy metadata |
| `sf project deploy preview` | Preview deployment |
| `sf project delete source` | Delete source metadata |
| `sf project generate manifest` | Generate a package.xml |

---

# Best Practices

- Always retrieve before making changes.
- Keep metadata synchronized with GitHub.
- Deploy only tested changes.
- Use descriptive commit messages.
- Do not commit credentials or secrets.
- Review changed metadata before committing.
- Keep Experience Cloud metadata together with related navigation and network changes.

---

> **NPH International GitHub Wiki**  
> Maintained by the **IT** team.  
> Follow the documented standards and version management strategy when working with Salesforce projects.