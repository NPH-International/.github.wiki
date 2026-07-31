# Solution Version Management

## Overview

When exporting a Power Platform solution, you are required to specify a **Solution Version**. This version uniquely identifies the release of the solution and helps track deployments across Development, Test, Acceptance, and Production environments.

Power Platform uses the following version format:

```text
major.minor.build.revision
```

Example:

```text
2.0.0.2
```

> **Note**
>
> All four numbers are required and must be integers.

---

## Version Structure

| Component | Purpose | When to Increase |
|-----------|---------|------------------|
| **Major** | Indicates significant functional or architectural changes. Usually represents a new release or milestone. | Breaking changes, major new functionality, or yearly releases. |
| **Minor** | Indicates new features that remain backward compatible. | New features, enhancements, or completed epics. |
| **Build** | Indicates development iterations within the same feature set. | Sprint releases, internal testing, or feature completion. |
| **Revision** | Indicates small updates or fixes. | Bug fixes, hotfixes, or deployment corrections. |

---

## Summary

Power Platform solution versions follow the format:

```text
major.minor.build.revision
```

Use each part of the version number to clearly communicate the scope of changes:

- **Major** = Breaking changes or major releases
- **Minor** = New features and enhancements
- **Build** = Development or sprint releases
- **Revision** = Bug fixes and hotfixes

Following a consistent versioning strategy makes deployments easier to track, simplifies troubleshooting, and provides a clear release history across all environments.