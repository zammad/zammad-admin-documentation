Managing Organizations via CSV Import
=====================================

If your organization has information about customers (or personnel)
already stored in a directory system that can export to CSV,
you can batch-import them into Zammad in just three steps.

.. figure:: /images/manage/organizations/import-or-update-organizations-via-csv.png
   :alt: The CSV import dialog
   :align: center

   Use the ``Import`` button to open the CSV import dialog.

Step 1: Inspect the sample .csv
-------------------------------

Use the link at the bottom of the CSV import dialog
(**Example CSV file for download**)
to see how Zammad expects you to format your organization data.

The file contains the organizations of your instance, one row each, and
carries their ticket sharing mode. It contains neither the selections of a
mode nor a column for them, and there is no other export of organizations.

Step 2: Export Your Organization Data to .csv
---------------------------------------------

Prepare your .csv file according to the format found in Step 1 above. Note that:

- the ``id`` attribute (column) should be left blank or removed entirely;
- the ``name`` attribute is **required**; and
- any other columns may be safely omitted
  as long as each row has the same number of fields (commas).

For instance:

.. code-block:: none

   name,sharing_mode,domain,domain_assignment,active,members
   Chrispresso Inc.,everyone,"",false,true,emma@chrispresso.com~~~jacob@chrispresso.com~~~chris@chrispresso.com
   Awesome Customer Inc.,everyone,"",false,true,emily@example.com~~~samuel@example.com~~~anna@example.com
   Zammad Foundation,none,"",false,true,nicole.braun@zammad.org

Several *organization members* can be added. Separate multiple values for one
field with ``~~~`` as above.

The ``sharing_mode`` column takes ``none``, ``per_role``, ``per_member`` or
``everyone``. The former ``shared`` column is still accepted: ``true`` sets
*Everyone* and ``false`` sets *None*.

To set the selections of a mode, add a ``sharing_role_ids`` or a
``sharing_member_ids`` column with the IDs of the roles or members. Separate
several values with ``~~~`` as well.

A row whose ``sharing_mode`` equals the stored one leaves the existing
selections alone, and a row without a selection column does not touch them.
Only an importing user with the ``admin.organization`` permission can change
the ticket sharing. Rows that would change it are rejected for any other
importing user.

Step 3: Import Your .csv to Zammad
----------------------------------

Once your raw organization data has been submitted,
Zammad will perform a test run to compute the number of affected records:

.. figure:: /images/manage/organizations/import-summary-before-importing.png
   :alt: CSV import test run and confirmation dialog
   :align: center
   :width: 70%

   CSV import always begins with a preview / test run.

.. note:: 🤔 **How does it know when to create new records and when to update?**

   Records are updated when the imported data contains a ``name`` that matches
   an existing organization entry.

Click **Yes, start real import** to proceed.
(If you're importing a lot of records, be patient—it may take a minute.)

That's it! 🎉🎉🎉
