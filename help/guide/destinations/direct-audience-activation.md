---
title: Activate Audiences Directly (1P Audience Activation) - Beta
description: Learn how to activate your own or shared first-party audiences without a project, select a destination, review field mappings, and set an activation schedule.
badgeBeta: label="Beta" type="Informative"
---

# Activate audiences directly (1P Audience Activation) {#activate-audiences-directly}

Use direct first-party (1P) audience activation in [!DNL Adobe Real-Time CDP Collaboration] to send audiences to a destination without creating a project. Activate audiences you own or audiences shared with you for first-party use.

Start from a configured destination or **[!UICONTROL Activated audiences]**, then select audiences and set the activation schedule.

To send and activate audiences through a collaboration project, see [Send and activate audiences in a project](/help/guide/collaborate/activate.md).

## Audience access for activation {#audience-access-for-activation}

Check the audience source to determine whether you need a grant before activation.

| Audience source | Access requirement |
| --- | --- |
| Your own audiences | You own the audiences. |
| Audiences shared with you | You need an active grant with direct activation permission. The provider retains ownership. |

{style="table-layout:auto"}

A virtual audience grant gives you access to a shared audience by reference without moving its data. You can then activate the audience to send its data to your selected destination.

For details about grants and provider controls, see [Virtual audience access (audience grants)](/help/guide/setup/virtual-audience-access.md).

## Prerequisites {#prerequisites}

Before you begin, confirm that you have:

* An audience you own or one shared through a qualifying first-party (1P) grant.
* A configured destination that you control and that supports direct activation.
* At least one match-key field mapping for the destination.

To activate a shared audience, confirm that its active, connection-scoped grant meets the [eligibility conditions](#check-shared-audience-access). Use the **[!UICONTROL Activation]** workspace. You do not need a project.

### Shared audience eligibility {#check-shared-audience-access}

The grant must meet each condition to support direct activation.

| Requirement | Condition |
| --- | --- |
| Sharing type | **[!UICONTROL Full Population]** |
| Audience permission | The grant includes direct activation permission. |
| Scope | The grant applies to the connection, not a single project. |
| Access duration | The grant is active, either indefinitely or within the specified date range. |

{style="table-layout:auto"}

### Destination field mappings {#review-destination-field-mappings}

Direct activation uses the match-key mappings configured for your destination. You do not select match keys during activation.

To configure cloud storage destination mappings, see [Map fields during destination setup](/help/guide/destinations/manage-destinations.md#map-fields).

## Start direct activation {#start-direct-activation}

To activate audiences directly, start from a configured destination or from the activated-audiences list.

### Start from a destination {#start-from-a-destination}

To open the workflow with a destination selected, start from that configured destination. First, open the **[!UICONTROL Activation]** workspace and select **[!UICONTROL Destinations]**. 

Next, select **[!UICONTROL Activate audiences]** from the actions for the destination you want to use.

The workflow opens with the destination selected. Then continue with [Configure the activation](#configure-the-activation).

### Start from activated audiences {#start-from-activated-audiences}

To choose a destination in the workflow, start from the activated audiences list. First, open the **[!UICONTROL Activation]** workspace and select **[!UICONTROL Activated audiences]**. 

Next, start the workflow by selecting **[!UICONTROL Activate audience]** on the page or by selecting the add icon (![Add an audience activation.](/help/assets/icons/plus.png)) and then **[!UICONTROL Activate audience]**.

The workflow opens without a destination selected. Then continue with [Configure the activation](#configure-the-activation).

## Configure the activation {#configure-the-activation}

To configure an activation, choose the audiences, destination, and schedule. All audiences in one activation use the same destination and schedule. First, browse your own audiences or audiences shared with you, then select the audiences to activate. Next, use the selected destination or choose a configured destination if none is selected. The workflow uses the [existing destination mappings](#review-destination-field-mappings). Finally, choose when to run the activation.

Before submitting, review the selected audiences, destination, and schedule.

The activation uses the audiences, destination, and schedule you select. For recurring activations, the system checks grant eligibility before each scheduled run.

## Access changes and scheduled runs {#access-changes-and-scheduled-runs}

Activate a shared audience only while the provider grant permits access.

| Access change | Effect |
| --- | --- |
| The grant expires | The system processes expiration hourly. The recipient loses virtual audience access after expiration is processed. |
| The provider revokes the grant | The recipient loses virtual audience access immediately. |
| A scheduled activation runs | The system checks the grant. Audiences with revoked or expired grants are not eligible for activation. |

{style="table-layout:auto"}

Expiration or revocation does not remove audience data already delivered to a destination.

## Next steps {#next-steps}

After you activate audiences, use these guides to manage destinations or collaborator connections.

* [Configure and manage cloud storage destinations](/help/guide/destinations/manage-destinations.md)
* [Manage collaborator connections](/help/guide/connect/manage-connections.md)
