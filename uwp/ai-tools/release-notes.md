---
layout: post
title: Release Notes - Syncfusion® UWP AI Coding Assistants | Syncfusion®
description: Explore the release notes for Syncfusion® UWP AI Coding Assistants, covering MCP Servers and usage Guidance.
platform: uwp
control: Syncfusion® UWP AI Coding Assistants Release Notes
documentation: ug
---

# Syncfusion® UWP AI Coding Assistants Release Notes

This document provides information about the changes and new features included in each version of the Syncfusion UWP AI Coding Assistants, including the [Syncfusion.UWP.MCP](https://www.nuget.org/packages/Syncfusion.UWP.MCP) MCP Server.

## MCP Server

**December 29, 2026**

**Features**

- Introduced remote HTTPS support for the Syncfusion UWP MCP Server through a Streamable HTTP endpoint.
- Added browser-based OAuth sign-in for supported MCP clients through Google, Microsoft, and Syncfusion Identity.
- Added API-key access for CI and headless agents.
- Added upgrade tools and the guided upgrade prompt for package migration planning, including `get_upgrade_versions`, `get_upgrade_guide`, and `upgrade_syncfusion`.
- Added license management tools for signed-in users, including `get_license_key` and `start_trial`.

**(v2.0.0) - September 7, 2026**

**Breaking Changes**

- Updated the MCP server to support the latest 2026-07-28 Model Context Protocol (MCP) specification, ensuring compatibility with the newest protocol standards and capabilities.

**(v1.0.0) - August 3, 2026**

**Feature**

- The [Syncfusion.UWP.MCP](https://www.nuget.org/packages/Syncfusion.UWP.MCP) .NET packages is now available on NuGet, enabling seamless integration of Syncfusion UWP controls with MCP-based workflows.
- Introduced the **search_docs** coding assistant tool, which provides contextual documentation, code samples, API guidance, and configuration examples for Syncfusion controls directly within the development workflow.
