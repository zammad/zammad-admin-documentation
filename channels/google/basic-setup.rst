Basic Setup
===========

To set up a new Google email channel in Zammad, you first have
to create an **OAuth client** in Google's Cloud console. Then you can connect
Zammad with your Google account and add as many mailboxes to Zammad as
you want.

If you already set up Google email channels via IMAP in Zammad, you can easily
migrate them to a Google channel. Follow the steps below but skip the step
"Add Account" and proceed with :ref:`migrate-channel`.

.. _register-oauth-google:

Configure OAuth App
-------------------

- Sign in to the `Google Cloud console <https://console.cloud.google.com/>`_.
- Create a new app if you don't have one already.
- Go to *APIs & Services > OAuth consent screen* and create an OAuth client.
- Choose **Web application** as type, provide a fitting name and add a redirect
  URI. You can find the redirect URI in the Google account settings dialog of
  Zammad by opening the configuration dialog via the ``Connect Google App``
  button (called **Your callback URL**).
- After saving your OAuth client, a dialog will be shown with the **Client ID**
  and the **Client secret**. Copy and add them to Zammad's app configuration
  dialog.
- Save the app configuration in Zammad by clicking the ``Submit`` button in the
  dialog.
- Switch back to Google's Cloud console and go to
  *APIs & Services > Enabled APIs & Services*. Click the button to add an API,
  search for ``Gmail API`` and select and enable it.
- Go to *OAuth consent screen > Data Access* and add a scope. Search for
  ``Gmail API`` and activate the API with the scope
  ``https://mail.google.com/``. Confirm and save it.

Now, you are technically ready to connect a Gmail mailbox to Zammad. Depending
on your scenario, you should also have a look at the **Audience** section in
the Cloud console. Either add a test account for the app or publish it for
production use.

Add Account
-----------

After you've registered an OAuth app, you can connect Gmail accounts to Zammad.

.. danger::
   - By default, Zammad will **delete all emails** in your inbox
     during the import process. Use the *Keep Messages on Server* setting to
     :ref:`disable this behavior <google-keep-messages-on-server>` or enable
     :ref:`archive mode <archive-mode-google>`.
   - Zammad will send an auto-reply message
     to every email it imports (including the old ones!).
     Make sure to :doc:`disable this behavior </manage/trigger>`
     prior adding an email account and to turn it back on once all your
     messages have been imported.

To connect your Google account, click on ``Add Account`` in Zammad. You will be
redirected to a consent dialog. Click through the screens and make sure
to select the desired Google account as well as to grant the permission for
email handling as you can see in the following screenshot.

.. figure:: /images/channels/google/consent-screen-email-permission.png
   :alt: Screenshot shows Google's consent screen with checked email permission
   :scale: 50%
   :align: center

After clicking on ``Continue``, you are redirected to Zammad where you can see a
dialog for specifying some settings for the channel:

.. figure:: /images/channels/google/add-channel-dialog.png
   :alt: Screenshot shows Zammad's add channel dialog
   :scale: 70%
   :align: center

Destination group
   The :doc:`group </manage/groups/index>` that incoming emails will be assigned
   to.

   Use :doc:`filters </channels/google/filters>` for more fine-grained sorting
   of incoming email.

Destination group > Sending email address
   Decide if the email address should be assigned to the selected group for
   outgoing emails.

   **Change to ...** will add this email address to the group
   for outgoing emails. This may overwrite an already assigned email address.

   **Do not change email address** doesn't assign an email address to the group
   or change it. If the group has no assigned email address, it stays empty.
   If the group already has an assigned email address, it stays the same.

.. _google-folder:

Folder
   Specify which folder (or *label*) to fetch from,
   or leave empty to fetch from ``INBOX``.
   If specifying a nested folder, be sure to use the full path,
   e.g. ``Inquiries/Tech-Support``.

   .. _google-keep-messages-on-server:

Keep messages on server
   Specify what happens to your emails after Zammad imports them:

   - ``no``: Zammad deletes all imported messages
   - ``yes``: Zammad marks imported messages as read. With this option,
     Zammad will only import unread messages. This means Zammad may miss
     messages if the mailbox is externally modified.

   .. note:: **Why does Zammad delete messages by default?**

      If you never clean up your inbox, you reach a storage limit some day
      and your mail server will start **rejecting incoming messages**.

      If you choose **yes** here, remember that it's your responsibility
      to clean out your inbox from time to time to keep it below its storage
      limit.

.. _archive-mode-google:

Archive Mode
   .. include:: /channels/email/accounts/archive-mode.rst

After successfully adding the Google account, you can adjust
the default group Zammad is going to assign incoming new tickets to.

.. figure:: /images/channels/google/change-destination-group.png
   :alt: Location of "Destination Group" setting for existing accounts
   :scale: 70%
   :align: center

Only **active** groups will be displayed. Changing this setting will not
reassign existing tickets to the new group.

.. _migrate-channel:

Migrate from Email Channel
--------------------------

Convert Email Channel to Google Channel
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Zammad provides a migration logic that allows you to migrate existing Google
accounts from an email channel into a Google channel.

.. note:: **Zammad is expecting specific settings.**
   In order for Zammad to display the migration option, it expects the channels
   hostname to be ``imap.gmail.com`` for IMAP and ``smtp.gmail.com`` for SMTP.

The easiest way to start the migration is to :ref:`register-oauth-google` for
your Google accounts before migrating. However, if you don't, Zammad will ask
you to provide your app credentials before allowing you to continue.

If you're ready to go, simply click on the ``Migrate now!`` button in the red
banner of the email channel in question. Zammad will redirect you to
Google and request you to authenticate and consent to said account.

After you pressed next you'll be redirect to Zammad's Google channel overview.
Your channel, if successful, is now migrated to an Google channel.

Rolling Back the Migration
^^^^^^^^^^^^^^^^^^^^^^^^^^

In case something went wrong, Zammad allows you to roll back the migration
for up to 7 days. You can do so by using the ``Rollback migration`` button in
the account details. For this time period, Zammad will remember your original
credentials and restore it if needed. These information will be removed
entirely after 7 days.

.. _google-system-notifications:

System Notifications
--------------------

On self-hosted installations, a Google Workspace mailbox can also deliver
Zammad's system notifications, such as ticket assignments, password resets and
invitations. The sign-in uses the OAuth app of the Google channel and creates
a delivery method of its own. Zammad neither reads nor changes the mailboxes
of the Google channel with it.

The consent screen asks for the same permissions as the account sign-in,
because Google accepts the SMTP sign-in only with the full mail scope
``https://mail.google.com/``.

- Go to *Channels > Google Email* and find the **Email Notification** panel
  below the account list.
- Click ``Add Google notifications``.
- Confirm with ``Sign in with Google``. Google asks for the account and the
  permissions. Your current delivery method stays in place until the sign-in
  has succeeded.
- After the sign-in, Zammad asks for the sender address, see below.

A mailbox has sending limits, and Google can delay or reject notifications
once a busy system reaches them. Use a different mailbox than the one that
sends ticket emails to your customers. For application mail, Google offers
its Workspace SMTP relay service instead. Notifications sent from a mailbox
may also be filtered more often.

Zammad has no setup of its own for the Workspace SMTP relay service. Enter it
as an SMTP server in the **Email Notification** panel on the Email page, see
:doc:`email notifications </channels/email/accounts/email-notification>`.

Notification Sender
^^^^^^^^^^^^^^^^^^^

After the sign-in, Zammad suggests the address of the connected mailbox, with
the product name as the display name. Zammad keeps the current sender as long
as the mailbox may send from it. If the mailbox refuses that sender, Zammad
switches to the mailbox address right away; the dialog still lets you change
the sender. To send from another address, add it as a send-as alias in Google
first. Otherwise Google sends the notifications from the mailbox address.

Reauthenticating
^^^^^^^^^^^^^^^^

The panel shows the delivery method with its protocol, the mailbox and the
sender address. If the connection fails, for example because the consent was
revoked, the mailbox was deleted or Google throttled the notifications, the
panel shows the error in a red box below the delivery method.
``Reauthenticate Google notifications`` repeats the sign-in.

To switch back to SMTP or the local MTA, open the **Email Notification** panel
on the Email page and click ``Edit``. Select the protocol and confirm. Zammad
fills in the settings that are saved for it and keeps them while the Google
mailbox delivers the notifications. To return to the Google delivery, sign in
again with ``Add Google notifications`` on this page.

Troubleshooting
---------------

My OAuth credentials stopped working
   Did you recently change your Google password? Google invalidates all your
   OAuth tokens whenever you change it.

How to use the Gmail account for outgoing system notifications?
   On **subscription/cloud-hosted instances**, you can't do that.
   Notifications will always come from
   “Notification Master <noreply\@your.zammad.domain>”.

   On **self-hosted instances**, connect the mailbox in the **Email
   Notification** panel of the Google channel, see
   :ref:`google-system-notifications`.

I successfully added my account, but Zammad isn't fetching new emails
   If you specified a :ref:`custom folder/label to fetch from <google-folder>`,
   are you sure incoming mail is arriving in that folder?
