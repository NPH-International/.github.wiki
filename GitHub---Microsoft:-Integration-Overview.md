# GitHub + Microsoft: Integration Overview

## Purpose

GitHub can act as the central source-control and collaboration layer for applications built around the Microsoft ecosystem.

At NPHI, this is particularly relevant for:

- Microsoft Teams
- SharePoint
- Power Apps
- Power Automate
- Power Platform Solutions
- Microsoft 365 integrations

The recommended principle is:

> **GitHub stores and versions the implementation; Microsoft 365 and Power Platform provide the runtime and collaboration experience.**

## Typical Architecture

```text
                         ┌─────────────────────┐
                         │       GitHub        │
                         │                     │
                         │ Source control      │
                         │ Pull requests       │
                         │ Issues              │
                         │ Actions / CI/CD     │
                         └──────────┬──────────┘
                                    │
                     ┌──────────────┼──────────────┐
                     │              │              │
                     ▼              ▼              ▼
              ┌────────────┐ ┌────────────┐ ┌──────────────┐
              │ SharePoint │ │   Power    │ │    Teams     │
              │            │ │  Platform  │ │              │
              │ Sites      │ │ Apps/Flows │ │ Apps/Bots    │
              │ Pages      │ │ Solutions  │ │ Workflows    │
              └────────────┘ └────────────┘ └──────────────┘