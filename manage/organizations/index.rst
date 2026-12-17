Organizations
=============

Organizations can be managed individually via UI, via CSV import or the API and
require the ``admin.organization`` permission.

.. note:: Be aware that agents can view and partially change organizations as
   well by opening the organization detail page by clicking an organization
   avatar.

.. figure:: /images/manage/organizations/general-view-of-a-busy-organization.png
   :alt: Creating and editing users directly in the Admin Panel
   :align: center
   :width: 80%

   The simplest way to manage organizations is directly in the organization
   detail view.

Learn more about managing organizations...

.. toctree::
   :maxdepth: 1

   via admin settings <via-admin-settings>
   via CSV import <via-csv-import>
   via REST API (system documentation) <https://docs.zammad.org/en/latest/api/intro.html>

**There are some technical limitations:**

- Organizations currently cannot be removed. The only exception
  is Zammad's :doc:`/system/data-privacy` function.
- Unlike users, agents cannot create new organizations.
  Check the :doc:`roles section </manage/roles/index>`
  to learn more.
- Because of how organization references work with users, external syncs
  like LDAP or Exchange *do not* support organization mapping. If this is
  relevant to you, consider domain based assignments.
- BIG organizations can cause *performance issues*. Especially organizations
  with many members can cause a fairly high system load if their members run
  many updates, for example ticket creations or frequent communication.

.. _organization-details-reference:

Reference Guide: Organization Details
-------------------------------------

Most of the attributes you can set on organizations are self-explanatory.
The ones that aren't are described below.

.. figure:: /images/manage/organizations/administrative-changing-organization-settings.png
   :alt: The edit organization dialog, showing the various organization detail fields
   :align: center
   :width: 75%

   User details can be set in the **New/Edit Organization** dialog.

Ticket sharing
   Selects which users of the organization can see and update the tickets of
   its other members. It applies to primary and secondary members alike, and
   users always see and update their own tickets.

   - **None** (default): users see and update their own tickets only. A typical
     use is an organization that only groups customers, for example a company
     whose departments handle their tickets independently of each other.
   - **Per role**: users in a selected role see and update all tickets of the
     whole organization. All selected roles form one single group, so a member
     of one role also sees the tickets of the members in the other selected
     roles. The picker offers the active roles with ``ticket.customer``, each
     with the number of this organization's members holding it, for example
     ``Customer (12)``. A typical use is an organization whose support staff
     works as one team, while the other employees only see their own tickets.
   - **Per member**: only the selected members form the group. They see and
     update all tickets of the whole organization. The picker offers the
     primary and secondary members of the organization. The desktop and mobile
     apps offer a search among the members instead of a full list. A typical
     use is a small team or a single coordinator, for which roles would be too
     broad.
   - **Everyone**: every member sees and updates all tickets of the whole
     organization. This replaces the former *Shared organization* option with
     the value ``yes``. A typical use is a small company in which everybody
     answers tickets.

   Members who are not part of the group see their own tickets only. Neither
   picker is required, and an empty selection grants nothing. A role
   or member that no longer qualifies stays in the list and grants nothing,
   for example a role that was deactivated or lost ``ticket.customer``, or a
   member who left the organization. Switching the mode discards the
   selection of the other mode. Zammad records changes of the mode and of the
   selections in the history of the organization.

   Only users with the ``admin.organization`` permission see the mode and the
   pickers and can change them. Agents without it see neither, and saving an
   organization leaves its ticket sharing untouched. The members of the
   organization cannot change the setting themselves.

   Organizations that existed before this setting was introduced migrate
   automatically: ``yes`` becomes *Everyone*, ``no`` becomes *None*. New
   organizations, including the example organization of a new installation,
   start with *None*.

   Users can belong to a primary and a secondary organization, and both count
   for the ticket sharing: the role picker counts the members of both
   relations, the member picker offers both, and Zammad grants access through
   both.

   .. danger::

      Wider ticket visibility can cause serious issues if you have e.g. human
      resources working in the same Zammad instance. Ticket sharing usually is
      relevant for support companies with fairly big customers and support
      contingents.

   Users with a ticket sharing grant also get access to the overviews that are
   reserved for shared organizations, such as the seeded **My Organization
   Tickets** overview. Learn more on :doc:`/manage/overviews`.

   The organization list shows a **Ticket sharing** column, and the search
   offers a **Shared organizations** shortcut with the query
   ``sharing_mode:(per_role OR per_member OR everyone)``.

   Conditions in overviews, triggers, SLAs, scheduler jobs, core workflows,
   report profiles and other settings offer **Ticket sharing** with the four
   modes. Conditions that were stored on the former *Shared organization*
   attribute are migrated automatically.

   If you want to provide ticket access to agents, please see the
   :ref:`permission-guide`.

   .. figure:: /images/manage/organizations/user-view-of-shared-organization-tickets.png
      :width: 80%
      :align: center
      :alt: Screenshot showing "My Organization Tickets" overview with tickets
            belonging to all organization members

      Members of an organization with a ticket sharing grant have access to
      organization based overviews

Domain based assignment
   Activating domain based assignment will cause Zammad to automatically add
   *newly created* users to said organization. This can greatly reduce your
   maintenance effort and is seen as workaround for not being able to map
   organizations via LDAP.

   The default value on creation dialogs is ``no``

Domain
   Add the email domain of the organization with this option. It's being used
   on user creation to determine the assignment. This option belongs to
   domain based assignment and is required if set to ``yes``.

   Currently, Zammad allows *one* domain per organization. You may also want
   to ensure to not use free mailer domains like ``gmail.com`` for these
   assignments.

VIP
   This flag is a way for your team to indicate high-status organizations. Just
   as with customers, you can set up special :doc:`/manage/trigger`,
   :doc:`/manage/scheduler` jobs, :doc:`/manage/slas`,
   and :doc:`/manage/overviews` just for VIPs.

   .. figure:: /images/manage/organizations/vip-org-in-a-ticket.png
      :alt: Ticket view showing a VIP organization's avatar with a crown on it
      :align: center
      :width: 90%

      VIP organizations are displayed with a crown above their avatars.

Note
   Notes are visible to all staff members, **including agents**.

   .. hint:: Are you using the **Note** field to keep track of specific
      organization individual information? Consider creating a separate field
      for this! Learn more in the :doc:`/system/objects` section.

Active
   Disabling this flag is a soft alternative to deleting an organization.
   So what's the difference?

   1. There is no way to restore a deleted organization;
      inactive organizations can be reactivated at any time.

   2. Inactive organizations still appear in search results:

      .. figure:: /images/manage/organizations/search-results-showing-organizations.png
         :alt: An inactive organization displayed in a quick search list
         :align: center

         A slashed-out 🏢 icon indicates an inactive organization.
         In other cases, inactive organizations are grayed out.
