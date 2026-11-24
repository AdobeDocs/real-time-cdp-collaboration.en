---
title: Virtual Audience Access (Audience Grants) for RMN - Beta
description: Learn how to share virtual audiences, find audiences shared with you, and manage permissions, access duration, and revocation in Real-Time CDP Collaboration.
badgeBeta: label="Beta" type="Informative"
---
# Virtual audience access (audience grants) for RMN {#virtual-audience-access}

To share audiences with connected partners, use virtual audience access in [!DNL Adobe Real-Time CDP Collaboration]. An audience grant gives the partner access to the full audience population through a persistent reference. You retain ownership, and no audience data moves when you grant access.

To use a shared audience, find the virtual audience in your inventory. Use the audience for activation or cohort audience creation within the grant permissions. For example, a retail media network (RMN) can grant advertisers access for cohort audience creation and activation.

## Audience access concepts {#audience-access-concepts}

To understand what you share and how a partner can use the audience, review the following terms.

| Term | Description |
| --- | --- |
| Provider | The organization that owns the audience and controls access. |
| Recipient | The connected partner that receives access to the audience. |
| Grant | Access to a shared audience, including permitted uses and access duration. |
| Virtual audience | A persistent reference to a provider-owned audience, available in the recipient inventory. |
| Full Population | Sharing that grants access to the entire audience population. |
| Connection scope | Access that applies to the connection between the provider and recipient, rather than a single project. |

{style="table-layout:auto"}

To activate a shared audience, you need direct activation permission.

Virtual audience access applies to a connection. Sharing within a project is a separate workflow and does not add virtual audiences to the recipient inventory.

To activate audiences through an existing collaboration project, see [Send and activate audiences in a project](/help/guide/collaborate/activate.md).

## Prerequisites {#prerequisites}

Before you grant or use virtual audience access, confirm that you meet the following requirements.

* For virtual audience grants, establish an active [connection with your collaborator](/help/guide/connect/establishing-connections.md).
* If you provide an audience, confirm that the audience is available to share.
* To confirm which actions are available, review the grant permissions for audiences shared with you.

The **[!UICONTROL Share audiences]** dialog displays the following permissions. Both permissions are selected and unavailable for editing.

| Audience permission | Permitted use |
| --- | --- |
| Direct activation | Activate a shared audience to a destination without a project when the audience meets the activation requirements. |
| [!UICONTROL Build new audience] | Use a shared audience as an input when building audiences. |

{style="table-layout:auto"}

## Share an audience {#share-an-audience}

To give a connected partner access to selected audiences, grant access to the full population and set the permitted uses and duration. Granting access does not activate the audiences. 

First, open the **[!UICONTROL Connect]** workspace and the recipient connection. 

![Overview of the provider connection in the Connect workspace.](../../assets/setup/virtual-audience-access/connection-overview.png)

Next, select **[!UICONTROL Audience access]** and choose the option for audiences you share with the partner.

The option includes the partner name. In this example, select **[!UICONTROL To FrameSix Media]**.

![The Audience access tab shows To FrameSix Media selected and the Grant access option.](../../assets/setup/virtual-audience-access/grant-access.png)

Then, select **[!UICONTROL Grant access]** to open the **[!UICONTROL Share audiences]** dialog.

In **[!UICONTROL Audiences]**, choose audiences from **[!UICONTROL Select audiences]** or select **[!UICONTROL Browse audiences]**.

The selected audiences appear in the dialog. Your organization retains ownership and management of the audiences.

![Select or browse audiences in the Share audiences dialog.](../../assets/setup/virtual-audience-access/share-audiences-selection.png)

Next, review the displayed permissions in **[!UICONTROL Permission]**. Direct activation permission lets the partner activate virtual audiences to their own destinations. **[!UICONTROL Build new audience]** lets the partner use virtual audiences to build new audiences. Both permissions are selected and unavailable for editing.

![Review permissions in the Share audiences dialog.](../../assets/setup/virtual-audience-access/share-audiences-permission.png)

Then, choose an option from **[!UICONTROL Duration]** in **[!UICONTROL Access duration]** to set how long the partner has access. Select **[!UICONTROL Always]** for access without an expiration date, or specify a date for time-limited access.

![The Share audiences dialog shows a selected audience, selected permissions, and Duration set to Always.](../../assets/setup/virtual-audience-access/share-audiences-duration.png)

Finally, review the selected audiences, permissions, and access duration, then select **[!UICONTROL Grant access]**.

The **[!UICONTROL Audience access]** tab lists the shared audiences with their status, identity count, access duration, permissions, and description.

![The Audience access tab lists two shared audiences with Active status, Always access, and their permissions.](../../assets/setup/virtual-audience-access/shared-audiences.png)

The shared audiences also appear in the recipient inventory as virtual references. You retain ownership. The recipient can activate an audience separately if the grant permits activation.

## Find and use shared audiences {#find-and-use-shared-audiences}

As a recipient, find shared audiences in the **[!UICONTROL Audience access]** tab of the provider connection. Use each audience within the grant permissions.

### Find shared audiences {#find-shared-audiences}

To find audiences shared by a provider and review their access details, open the provider connection. First, open the **[!UICONTROL Connect]** workspace and the provider connection. 

Next, select **[!UICONTROL Audience access]** and choose the option for audiences shared by the provider.

The option includes the provider name. In this example, select **[!UICONTROL From FrameSix Media]**.

Finally, review the shared audiences and their access details.

![The Audience access tab shows an audience shared by FrameSix Media. The table lists its status, access duration, and permissions.](/help/assets/setup/virtual-audience-access/virtual-audience-access-shared-with-me.png)

### Build audiences {#build-audiences}

To build an audience from a shared audience, you need **[!UICONTROL Build new audience]** permission. For example, combine a shared audience with your own audience to create a new audience.

The new audience belongs to you. The provider retains ownership of the source audience.

### Activate shared audiences {#activate-shared-audiences}

For direct activation of a virtual audience, confirm that the grant meets these conditions.

| Requirement | Condition |
| --- | --- |
| Sharing type | Full Population |
| Audience permission | You have direct activation permission for the audience. |
| Grant status | Active. Access is indefinite or within the specified date range. |

{style="table-layout:auto"}

To send an eligible audience to a destination, use the **[!UICONTROL Activate]** page. You do not need a project.

For more information, see [Activate audiences directly (Beta)](/help/guide/destinations/direct-audience-activation.md).

If an audience does not meet the requirements, you cannot select the audience for direct activation. Collaboration checks eligibility again on every scheduled activation run.

## Manage audience access {#manage-audience-access}

As a provider, you control how long access lasts. Only you can change the grant expiration or revoke access.

### Access duration {#access-duration}

Choose an access duration when you create the grant.

| Duration | Behavior |
| --- | --- |
| [!UICONTROL Always] | Access has no automatic expiration. You can revoke the grant. |
| Date range | Access lasts for the specified date range. Collaboration processes expiration hourly. |

{style="table-layout:auto"}

To extend access, set a future expiration date or change the duration to indefinite access. Either change also reactivates an expired grant.

### Access expiration {#access-expiration}

Collaboration checks for expired grants hourly. When Collaboration marks a grant as expired, the recipient loses virtual access to the audience.

### Revoke access {#revoke-access}

To remove virtual access immediately, revoke the active or expired grant.

![The Revoke access dialog warns that the partner will lose access to the shared audience. The Revoke access option is highlighted.](/help/assets/setup/virtual-audience-access/revoke-virtual-access.png)

## Next steps {#next-steps}

After you grant or receive audience access, use the following guides to prepare for activation or manage collaborator connections.

* [Configure and manage cloud storage destinations](/help/guide/destinations/manage-destinations.md)
* [Manage collaborator connections](/help/guide/connect/manage-connections.md)
