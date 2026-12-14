Accounts
========

You can connect to user and shared mailboxes in your M365 environment.
Follow the steps below and skip not applicable parts.

First Steps
-----------

- Only relevant for self-hosted Zammad instances: Check your FQDN under
  *Settings > System > Fully Qualified Domain Name* in the admin interface of
  Zammad. If it is not correct, change it now. Otherwise the setup of the
  channel will fail.
- Go to *Channels > Microsoft 365 Graph Email* and click on
  ``Connect Microsoft 365 App``. Copy the provided callback URL.

Configuration
-------------

Go to Microsoft's `Entra admin center <https://entra.microsoft.com/#home>`_ and
log in as an administrator (at least application administrator permission is
required).

Create App
^^^^^^^^^^

.. figure:: /images/channels/microsoft365-graph/register-app.png
  :align: center
  :alt: Screenshot shows Entra admin center with application registration screen.

- Create a new app by going to *Applications > App registrations* and select
  ``New registration``.
- Enter a fitting name and select an account type. Supported types are:

  - Accounts in this organizational directory only (single tenant)
  - Accounts in any organizational directory (any Microsoft Entra ID tenant, multitenant)

- Under **Redirect URI**, select **Web** as platform and paste your already
  copied callback URL from Zammad.
- Click on ``Register``.

.. figure:: /images/channels/microsoft365-graph/app-overview.png
  :align: center
  :alt: Screenshot shows Entra admin center with application overview screen.

- In the overview screen, copy the **Application (client) ID**, switch to Zammad
  and paste it in the **Client ID** field in the dialog.
- Only required for single tenant setup: copy the **Directory (tenant) ID** and
  paste it in the **Tenant UUID/Name** field in Zammad.

Create Secret
^^^^^^^^^^^^^

.. figure:: /images/channels/microsoft365-graph/secret.png
  :align: center
  :alt: Screenshot shows Entra admin center with client secret screen.

- In Entra, go to **Certificates & secrets** and add a secret by clicking the
  ``New client secret`` button.
- Enter a description, set an expiry duration and click ``Add``.
- Copy the string under **Value**, this is the secret. Paste it to Zammad in the
  **Client Secret** field.

  .. warning::
     Make sure to copy the **value**, not the ID. Otherwise your setup fails.

Configure API Permissions
^^^^^^^^^^^^^^^^^^^^^^^^^

.. figure:: /images/channels/microsoft365-graph/api-permissions.png
  :align: center
  :alt: Screenshot shows Entra admin center with api permission screen.

- Go to **API permissions** and ``Add a permission``.
- Select **Microsoft Graph** and **Delegated permissions**.
- Add the following permissions:

  - ``offline_access``
  - ``openid``
  - ``profile``
  - ``Mail.ReadWrite``
  - ``Mail.Send``
  - ``Mail.ReadWrite.Shared``
  - ``Mail.Send.Shared``

Save it by clicking the ``Add permissions`` button.

An app that is only used for notification delivery needs fewer permissions,
see :ref:`microsoft365-graph-system-notifications`.

Additional Steps for Shared Mailboxes
-------------------------------------

If you want to fetch email from a shared mailbox, you have to perform additional
steps:

- Log in to the `Exchange admin center <https://admin.exchange.microsoft.com>`_.
- Go to *Recipients > Mailboxes*, select the mailbox and click on
  ``Mailboxes delegation``.
- Under **Send as**, click on ``Edit`` and ``Add members``. Search and select
  the user from which you want to access the mailbox and ``Save`` it.
- Do the same for **Read and manage (Full Access)**.

Configure the Channel in Zammad
-------------------------------

App Configuration
^^^^^^^^^^^^^^^^^

.. figure:: /images/channels/microsoft365-graph/connect-app-dialog.png
  :align: center
  :alt: Screenshot shows Zammad's app configuration dialog.

If you followed this guide, you already should have pasted your app information.
If not, here is a short summary:

- In Zammad's channel configuration, click on ``Configure App``.
- Enter your app details:

  - **Client ID**: *Application (client) ID*
  - **Client Secret**: *Value* (not the "Secret ID"!) from client secret
  - **Tenant UUID/Name**: *Directory (tenant) ID* (not required for shared
    mailboxes)
- Click on ``Submit``.

Add Account
^^^^^^^^^^^

Now you can add your account to Zammad. Do so by clicking the ``Add account``
button in the top right corner. Select the correct mailbox type. In case you
selected **Shared Mailbox**, you have to enter the email address of the shared
mailbox. Confirm by clicking the ``Authenticate`` button, enter your credentials
and confirm the requested permissions by clicking the ``Accept`` button.

.. figure:: /images/channels/microsoft365-graph/add-account-dialog.png
  :align: center
  :alt: Screenshot shows Zammad's dialog for account configuration.

After that, Zammad will ask you to assign a destination group. Select a group
which should (initially) handle the incoming tickets of this channel.
Additionally, you can decide if assign the email address should be assigned to
the selected group for outgoing emails
(*Destination group > Sending email address*). Choose between:

- **Change to ...** to add this
  email address to the group for outgoing emails. This may overwrite an already
  assigned email address.
- **Do not change email address** if you don't want assign an email address to
  the group or change it. If the group has no assigned email address, it stays
  empty. If the group already has an assigned email address, it stays the same.

You can also specify a folder from which Zammad should fetch emails from. If
you do so, make sure that the emails are routed to this folder somehow.
Otherwise, you won't receive tickets. Leave it empty to fetch all emails from
the inbox. After that, choose if fetched emails should remain on the server or
not.

Depending if there are already email messages in this account, the archive mode
dialog may be shown.

.. _archive-mode-microsoft365-graph:

.. include:: /channels/email/accounts/archive-mode.rst

Now your channel is ready and can be used! If something doesn't work, have
a look at the :doc:`common errors section <common-errors>`, where you can
find common errors related to the M365 configuration.

Using Aliases
^^^^^^^^^^^^^

In case you want to use secondary addresses (aliases), make sure to add the
aliases to the desired mailbox first. You can find additional information in
Microsoft's documentation:

- https://learn.microsoft.com/en-us/graph/outlook-send-mail-from-other-user
- https://learn.microsoft.com/en-us/microsoft-365/admin/email/add-another-email-alias-for-a-user

To add an alias, click on ``+ Add`` in the **Email Address** section and provide
the requested information. It works the same way as for other email based
channels. Because of this, have a look at the
:doc:`section in the standard email configuration </channels/email/accounts/secondary-addresses>`
for more information.

Re-Authenticate
^^^^^^^^^^^^^^^

If your token got invalid, you have to replace the token due to other reasons,
you want to use a shared mailbox with another user, you can use the
``Re-Authenticate`` button.

In case you are using an user mailbox, the new user has to match the
existing one, otherwise it will result in a user mismatch error. In this case,
you should delete the channel and add a new account.

Request Admin Consent
^^^^^^^^^^^^^^^^^^^^^

It is possible to request the permissions via admin consent. In this case
Zammad will request necessary permissions for you from your admin, and then your
admin (if it's not the same user as you) can accept them on Microsoft side.
Trigger this process via the ``Request Admin Consent`` button in Zammad.

.. _microsoft365-graph-system-notifications:

System Notifications
--------------------

On self-hosted installations, a Microsoft 365 mailbox can also deliver
Zammad's system notifications, such as ticket assignments, password resets and
invitations. The sign-in uses the app that is configured for the Microsoft 365
Graph channel, creates a delivery method of its own and sends over Microsoft
Graph instead of SMTP. Zammad neither reads nor changes the mailboxes of the
channel with it.

For a shared mailbox, the account you sign in with needs the Send As
permission for it.

- Go to *Channels > Microsoft 365 Graph Email* and find the
  **Email Notification** panel below the account list.
- Click ``Add Graph notifications``.
- Choose **User mailbox** or **Shared mailbox**. For a shared mailbox, enter
  its address.
- Confirm with ``Sign in with Microsoft``. Microsoft asks for the account and
  the permissions. Your current delivery method stays in place until the
  sign-in has succeeded.
- After the sign-in, Zammad asks for the sender address, see below.

A mailbox has sending limits, and Microsoft can delay or reject notifications
once a busy system reaches them. Use a different mailbox than the one that
sends ticket emails to your customers. Notifications sent from a mailbox may
also be filtered more often. For application mail, Microsoft offers High
Volume Email and Azure Communication Services Email. High Volume Email
delivers to recipients inside your tenant only.

Zammad has no setup of its own for Azure Communication Services Email. Enter
it as an SMTP server in the **Email Notification** panel on the Email page,
see :doc:`email notifications </channels/email/accounts/email-notification>`.

High Volume Email is available on the Microsoft 365 IMAP channel only, see
the :doc:`HVE page </channels/microsoft365/hve>`.

Notification-Only Permissions
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

An app that is only used for notification delivery needs these delegated
permissions of Microsoft Graph:

- ``Mail.Send``
- ``Mail.Send.Shared``
- ``offline_access``
- ``openid``
- ``profile``

An app that also serves an email account channel keeps its full set. A tenant
that already consented to the full set sees no additional consent request.

Notification Sender
^^^^^^^^^^^^^^^^^^^

After the sign-in, Zammad suggests the address of the connected mailbox, with
the product name as the display name. Zammad keeps the current sender as long
as the mailbox may send from it. If the mailbox refuses that sender, Zammad
switches to the mailbox address right away; the dialog still lets you change
the sender. To send from another address, configure it as an alias of the
mailbox on the Microsoft 365 side first.

Reauthenticating
^^^^^^^^^^^^^^^^

The panel shows the delivery method with its protocol, the user and the shared
mailbox, if one is set, and the sender address. If the connection fails, for
example because the consent expired, the mailbox was deleted or Microsoft
throttled the notifications, the panel shows the error in a red box below the
delivery method. ``Reauthenticate Graph notifications`` repeats the sign-in.

To switch back to SMTP or the local MTA, open the **Email Notification** panel
on the Email page and click ``Edit``. Select the protocol and confirm. Zammad
fills in the settings that are saved for it and keeps them while the Microsoft
365 mailbox delivers the notifications. To return to the Graph delivery, sign
in again with ``Add Graph notifications`` on this page.