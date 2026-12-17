---
title: Parent and Child Accounts
description: Create a child account in Real-Time CDP Collaboration by selecting a parent during setup.
badgeBeta: label="Beta" type="Informative"
hide: true
---

# Parent and child accounts {#parent-and-child-accounts}

Connect a new account to an existing account in Real-Time CDP Collaboration by selecting a parent during setup.

## Account relationships {#account-relationship-concepts}

When you create a child account, Collaboration automatically connects it to the parent account you selected. Parent and child describe the relationship between accounts, not their roles as advertisers or publishers.

In a typical retail media network setup, the network uses a publisher account as the parent. The brands use advertiser accounts as children.

## Prerequisites {#prerequisites}

Confirm that your organization has access to child account creation. This feature is available only to selected organizations.

Make sure you can open the account setup workflow in Collaboration. For general access guidance, see the [access control overview](/help/guide/permissions/overview.md).

Identify an existing Collaboration account in your organization to use as the parent. You can select any collaborator type, subject to the [known limitations](#known-limitations).

## Create a child account {#create-a-child-account}

Open the [account setup workflow](/help/guide/setup/onboard-account.md#set-up-account). In **[!UICONTROL Details]**, enter an **[!UICONTROL Account name]** and select the **[!UICONTROL Role]** and **[!UICONTROL Industry]**.

Next, select the account you identified from **[!UICONTROL Parent account]**.

![The Details step of Set up account shows an existing account selected in the Parent account field.](../../assets/setup/create-child-account/select-parent-account.png)

You do not need to configure match keys. The **[!UICONTROL Match keys]** step disappears after you select a parent. When you create the child account, the child inherits match keys and use cases from the parent.

Complete the remaining required account details, then select **[!UICONTROL Complete]**. A confirmation dialog confirms that the child account was created successfully.

![The My account tab displays the new child account profile and the Account created successfully notification.](../../assets/setup/create-child-account/child-account-created.png)

## Find the parent connection {#find-the-account-connection}

To find the connection to the parent, first switch to the child account.

Next, open **[!UICONTROL Connect]** and select **[!UICONTROL My connections]**. Find the parent by the account name you selected during setup.

![The My connections tab in the child account shows the parent account card with an Active status and the View connection action.](../../assets/setup/create-child-account/parent-account-in-my-connections.png)

Select **[!UICONTROL View connection]** to open the connection details. For more information, see [View a connection](/help/guide/connect/manage-connections.md#view-connection).

## Find a child account {#view-and-filter-accounts}

To find a child account by name, first switch to its parent account.

Next, open **[!UICONTROL Connect]** and select **[!UICONTROL My connections]**. Under **[!UICONTROL Existing connections]**, find the child account.

![The Existing connections section in the parent account shows the child account card with an Active status and the View connection action.](../../assets/setup/create-child-account/child-account-in-existing-connections.png)

Select **[!UICONTROL View connection]** to open the connection details.

## Known limitations {#known-limitations}

The following limits apply when you create a child account or manage its relationship:

* You cannot use a child account as the parent of another child account.
* Each child account can have only one parent account.
* You cannot convert an existing account to a child account by assigning it to a parent.
* You cannot remove the parent relationship from a child account.

## Next steps {#next-steps}

After you create a child account, you can grant access to parent account audiences through an eligible connection. If the grant permits audience building, you can also use the shared audiences to build new audiences in the child account. If your organization has access to direct activation, you can set it up separately.

* [Grant access to parent account audiences](/help/guide/setup/virtual-audience-access.md#share-an-audience)
* [Find and use shared audiences](/help/guide/setup/virtual-audience-access.md#find-and-use-shared-audiences)
* [Check direct activation prerequisites](/help/guide/destinations/direct-audience-activation.md#prerequisites)
* [Configure and manage destinations](/help/guide/destinations/manage-destinations.md)
