---
title: Activate Audiences Directly (1P Audience Activation) - Beta
description: Learn how to activate your own or shared first-party audiences without a project, select a destination, review field mappings, and set an activation schedule.
---
# Activate audiences directly (1P Audience Activation) - Beta {#activate-audiences-directly}

Use direct first-party (1P) activation in [!DNL Adobe Real-Time CDP Collaboration] to send audiences to a destination without creating a project. Activate your own audiences or audiences that a provider shares with you for first-party use.

Start from a configured destination or the **[!UICONTROL Activated audiences]** section, select audiences, and set the activation schedule.

To send and activate audiences through a collaboration project, see [Send and activate audiences in a project](/help/guide/collaborate/activate.md).

## Audience access for activation {#audience-access-for-activation}

The audience source determines whether you need a grant before you activate.

| Audience source | Access requirement |
|---|---|
| Your own audiences | You own the audiences you select for activation. |
| Audiences shared with you | You have an active grant with direct activation permission. The provider retains ownership. |

{style="table-layout:auto"}

A virtual audience grant gives you access through a reference. Sharing the audience does not move data. Activation sends audience data to the destination you select.

For details about grants and provider controls, see [Virtual audience access (audience grants)](/help/guide/setup/virtual-audience-access.md).

## Prerequisites {#prerequisites}

Before you begin, make sure you have:

* An audience you own, or an audience shared with you through a qualifying first-party (1P) grant.
* An available, configured destination that you control and that supports direct activation. 
* At least one match-key field mapping configured for the destination.

To activate a shared audience, you need an active, connection-scoped grant that meets the [shared audience eligibility conditions](#check-shared-audience-access). Use the standalone **[!UICONTROL Activation]** workspace for direct activation. You do not need a project.

### Shared audience eligibility {#check-shared-audience-access}

The grant must meet all the following conditions for direct activation.

| Requirement | Condition |
|---|---|
| Sharing type | Full Population |
| Audience permission | You have direct activation permission for the audience. |
| Scope | Access applies to the connection, not a single project. |
| Access duration | The grant is active, either indefinitely or within the specified date range. |

{style="table-layout:auto"}

### Destination field mappings {#review-destination-field-mappings}

Direct activation uses the match-key field mappings already configured for the destination. You do not select match keys during activation.

To configure cloud storage destination mappings, see [Map fields during destination setup](/help/guide/destinations/manage-destinations.md#map-fields).

## Start direct activation {#start-direct-activation}

Choose an entry point based on whether you have already selected a destination.

### Start from a destination {#start-from-a-destination}

Use a configured destination to start with the destination already selected.

1. Open the **[!UICONTROL Activation]** workspace and select **[!UICONTROL Destinations]**.
1. For the destination you want to use, select **[!UICONTROL Activate audiences]** from the destination actions.

The activation workflow opens with the destination selected. Continue with [Configure the activation](#configure-the-activation).

### Start from activated audiences {#start-from-activated-audiences}

Use the activated-audiences entry point to choose a destination in the activation workflow.

1. Open the **[!UICONTROL Activation]** workspace and select **[!UICONTROL Activated audiences]**.
1. Select **[!UICONTROL Activate audience]**.

Alternatively, select the add icon (![Add an audience activation.](/help/assets/icons/plus.png)), then select **[!UICONTROL Activate audience]**.

The workflow opens without a selected destination. Continue with [Configure the activation](#configure-the-activation).

## Configure the activation {#configure-the-activation}

Select the audiences, destination, and schedule for the activation. All audiences in one activation use the same destination and schedule.

Use the following requirements to configure the activation.

| Setting | Action |
|---|---|
| Audiences | Browse your own audiences or audiences shared with you, then select the audiences to activate. |
| Destination | Use the selected destination or choose a configured destination if none is selected. |
| Field mappings | Activation uses the [existing destination mappings](#review-destination-field-mappings). |
| Schedule | Choose when to run the activation. |

{style="table-layout:auto"}

Review the selected audiences, destination, and schedule before you submit the activation.

Collaboration creates the activation with the audiences, destination, and schedule you specify. Recurring activations check grant eligibility again on each scheduled run.

## Access changes and scheduled runs {#access-changes-and-scheduled-runs}

A shared audience remains available for activation only while the provider grant permits access.

| Access change | Effect |
|---|---|
| The grant expires | Collaboration processes expiration hourly. An expired grant no longer provides virtual audience access. |
| The provider revokes the grant | Virtual audience access ends immediately. |
| A scheduled activation runs | Collaboration checks the grant again. An audience with a revoked or expired grant no longer qualifies for activation. |

{style="table-layout:auto"}

Expiration or revocation does not remove audience data already delivered to a destination.

## Next steps {#next-steps}

After you activate audiences, use the following guides to manage destinations or review collaborator connections.

* [Configure and manage cloud storage destinations](/help/guide/destinations/manage-destinations.md)
* [Manage collaborator connections](/help/guide/connect/manage-connections.md)
