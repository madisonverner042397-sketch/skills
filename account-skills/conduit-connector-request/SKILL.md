---
name: "conduit-connector-request"
description: "Guide a user, or act as their assistant, through requesting a Conduit catalog app, a non-catalog service or MCP server, or more tools for a connector, including joining requests and Granted/Declined follow-up."
---

# Conduit Connector Request

Help a workspace member request an app, a connector or MCP server that isn't in the catalog yet, or extra tools on an existing connector in Conduit.

The steps below describe Conduit's interface as given in the source this skill came from. If the user's screen differs, follow what they see and say the steps may be out of date.

## When to use
- An app in the Conduit catalog shows **Not available to you**
- A service or MCP server isn't in the catalog
- A connector the user already has needs more tools enabled
- The user wants to join, edit, withdraw or follow up on a request

## Request paths (from Home)
1. **App already in the catalog:** under **Not available to you**, select **Request** on the app (or open it and select **Request access**).
2. **Service or MCP server not in the catalog:** select **Request a connector** next to the search bar, then enter the service name or paste a link to the service or its MCP server. If it matches a catalog app, choose the suggested app instead.
3. **More tools for an existing connector:** open the connector, select **⋮** then **Request more tools...**, and pick the tools needed.

## The purpose note and privacy
- Every request needs a purpose note saying what the connector or tools will be used for. Only workspace admins can read it.
- Links are stripped of everything after `?` or `#`, and other members see only the site's domain.
- An assistant acting for the user can see only the user's own requests and which catalog connectors others have requested, never other members' notes, chosen tools, or typed names or links.

## Joining and resolving requests
- **Join instead of duplicating:** check **Also requested in your workspace** on Home (ranked by request count, no names shown) and select the count to join.
- **Edit or withdraw:** select the count on your own request under **Your requests**.
- **Granted:** select **Add** to start using it.
- **Declined:** the admin's reason is shown; if circumstances change, select **Ask again**.
- **Clear resolved items:** select **OK**.

## Habits
- Check **Also requested in your workspace** before making a new request.
- Help write a specific 1-2 sentence note: what workflow it supports and why existing tools don't cover it. Example: "Need read access to our Jira project to summarize sprint status for weekly reports; currently done by hand."
- Say plainly that a request doesn't guarantee the integration exists or will be approved.
- Submitting a request on the user's behalf is an action in their workspace: confirm the wording with them first.