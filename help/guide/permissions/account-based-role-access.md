---
title: Set Up Account-Based Role Access
description: Learn how to create a role for a specific account in Adobe Real-Time CDP Collaboration. Assign users to the role so each team can access the right account.
hide: true
---

# Set up account-based role access

Use account-based role access in Adobe Real-Time CDP Collaboration to restrict users to specific accounts. Create a custom role, associate it with one or more Collaboration accounts, and assign users to the role.

## Before you begin

You need the **[!UICONTROL Collaboration Manager]** role to create accounts and manage permissions. The role grants access to all existing and future Collaboration accounts in the organization. That access includes the data, audiences, connections, and workflows associated with those accounts.

## Create an account-specific role

Create a separate Collaboration account when a team or brand needs to manage its work separately. Then create a role for the account.

1. Create a Collaboration account for the team.
1. Open the **[!UICONTROL Permissions]** workspace.
1. Select **[!UICONTROL Create Role]**.
1. Enter a role name.
1. Select **[!UICONTROL Collaboration]** from the product dropdown.
1. Select the Collaboration account the users should access.
1. Assign the Collaboration resource permissions the team needs.
1. Save the role.

## Assign users to the role

Add the people who need access to the account.

1. Open the new role.
1. Select **[!UICONTROL Add Users]**.
1. Search for and select the users you want to add.
1. Select **[!UICONTROL Save]**.

The custom role grants access only to the Collaboration accounts associated with that role.

## Example: Restrict access by team

A sports league manages three teams in one Collaboration organization. Create a separate account and custom role for each team:

| Collaboration account | Custom role |
| --- | --- |
| Team 1 | Team 1 Users |
| Team 2 | Team 2 Users |
| Team 3 | Team 3 Users |

Assign users to the role for their team. For example, the Team 1 Users role grants access to the Team 1 account, not to Team 2 or Team 3.
