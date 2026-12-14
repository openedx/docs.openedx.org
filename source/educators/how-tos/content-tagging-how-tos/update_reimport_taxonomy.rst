.. _Update/Re-import a taxonomy:

Update/Re-import a taxonomy
###########################

.. tags:: educator, how-to

.. note::

    Users must be organization or instance level administrators in order to
    import taxonomies.

In order to update taxonomies, they must be updated locally and re-imported.
This document walks through that process.

Updating a taxonomy locally
***************************

Before a taxonomy can be re-imported, it must be updated locally. Here's how to
do that.

#. Export the taxonomy you wish to update. See :ref:`import-export-taxonomy` for
   instructions on how to export.

#. Open the file locally. It should look like this:

   .. image:: /_images/educator_how_tos/taxonomy-csv-export.png
      :alt: A screenshot showing a CSV export of a taxonomy in Google Sheets. There are three columns labeled "id", "value", and "parent_id".

#. Find the tag that you wish to modify. To rename a tag, change its entry in
   the “Value” column. To move a tag under a different parent or to change its
   ``id``, follow the :ref:`taxonomy-reimport-file-rules`.

   .. image:: /_images/educator_how_tos/taxonomy-csv-modify-tag.png
      :alt: A screenshot showing a CSV export of a taxonomy in Google Sheets. A value in the second column, labeled "value", is highlighted in yellow.

   .. note::

      Do not change a tag's ``id`` directly. The ``id`` is how the re-import
      matches each row to an existing tag, so a changed ``id`` deletes the
      old tag and creates a new one. To give a tag a new ``id``, add a
      ``previous_id`` column, put the current ``id`` in it, and put the new
      ``id`` in the ``id`` column. See :ref:`tag-ids-for-taxonomy-import`
      for more detail.

#. Once you've finished making changes, export the file as a CSV or JSON file
   and navigate back to the Taxonomy Dashboard.

#. Find the taxonomy you wish to update. Click on the three-dot menu and click
   on :guilabel:`Re-import`:

   .. image:: /_images/educator_how_tos/taxonomy-three-dot-reimport.png
      :alt: A screenshot showing the Re-import option in the three-dot menu from a taxonomy card on Studio Home.

#. You will be prompted with an option to export and save a copy of the taxonomy
   in its current state, before updating it. During the update process, the
   current taxonomy will be replaced with the updated version, and its advisable
   to keep a copy of the current version in case something goes wrong in the
   updating process.

#. After exporting a copy of your taxonomy in its current state, click :guilabel:`Next`.

#. Find your local file, upload, and click :guilabel:`Import`.

#. You will be prompted to accept a list of changes. If everything looks ok,
   click :guilabel:`Continue`:

   .. image:: /_images/educator_how_tos/taxonomy-reimport-diff.png
      :alt: A screenshot showing a pop-up that lists the changes between the current taxonomy and the newly reimported one.

   If the file breaks one of the :ref:`taxonomy-reimport-file-rules`, this
   step lists the errors and the import cannot continue. The taxonomy is not
   changed. Correct the file and upload it again.

#. You will be prompted with a notification when the re-import is complete.

#. To view your newly imported taxonomy, find the taxonomy card in your taxonomy
   listing and click the title. You will see your taxonomy and all its
   associated tags in the taxonomy view page.

.. _taxonomy-reimport-file-rules:

Rules for the re-import file
****************************

A re-import replaces the whole taxonomy with the contents of the file. Studio
checks the file against the rules in this section before it changes anything.
An error will cause the entire file to be rejected. These rules apply to all taxonomy
types, and the order of the rows in the file does not affect them.

Rows, IDs, and values
=====================

* Every row needs an ``id`` and a ``value``.
* A tag that is no longer in the file is deleted, and content that used the tag
  will no longer show it.
* Each ``id`` can appear only once in the file. Studio does not distinguish
  uppercase from lowercase letters when it compares IDs, so ``ABC-1`` and
  ``abc-1`` are the same ID.
* Each ``value`` can appear only once in the file. Upper and lowercase letters are not distinguished for values, either. Do not use two values that
  differ only in uppercase and lowercase letters.
* A row cannot take the value that a different tag in the file has before the
  import. For this reason, two tags cannot exchange their values in one
  re-import.
* To change a tag's ``id``, use the ``previous_id`` column. See
  :ref:`tag-ids-for-taxonomy-import` for the rules that apply to it.

Parent tags
===========

The ``parent_id`` column makes a tag a child of another tag. The file includes
the whole taxonomy, so check the ``parent_id`` of every row, not only the
rows being changed.

* A ``parent_id`` must be the ``id`` of another row in the same file.
* A row with an empty ``parent_id`` becomes a top-level tag, even if the tag
  had a parent before the import.
* When a parent's row is removed from the file to delete that tag, update each
  of its child tags that stays in the file. Either clear the child's
  ``parent_id`` to make it a top-level tag, or change it to the ``id`` of
  another parent. A child that becomes a top-level tag or moves under another
  tag remains the same tag and stays on the content that uses it.
* When a row gives a parent a new ``id`` with ``previous_id``, each of its
  child rows must use the new ``id`` as its ``parent_id``.
* A tag cannot be its own parent or the parent of one of its own ancestors.
* A taxonomy can be at most six levels deep.

Parent errors and how to fix them
=================================

.. list-table::
   :header-rows: 1
   :widths: 55 45

   * - Error
     - How to fix it
   * - ``Row 4: Unknown parent tag (tag_100). Add a row for the parent to
       your file.``
     - No row in the file and no tag in the taxonomy has the ID ``tag_100``.
       Add a row for the parent, or correct the ``parent_id`` of row 4.
   * - ``Row 2: Parent tag tag_3 is deleted by this import, because the file
       has no row for it. Add a row for tag_3 or change the parent_id.``
     - The taxonomy has a tag ``tag_3``, but the file has no row for it, so
       the re-import deletes it. Add a row for ``tag_3`` to keep it, or
       clear or change the ``parent_id`` of row 2.
   * - ``Row 3: Parent tag COMP-P is renamed to COMP-P2 in this file; use
       COMP-P2 as the parent_id.``
     - Another row gives the parent a new ``id``. Change the ``parent_id`` of
       row 3 to the new ``id``.
   * - ``Row 1's parent_id (new_b) creates a parent cycle.``
     - Following the ``parent_id`` values from row 1 leads back to row 1.
       Studio reports each cycle once, on the first of its rows in the file.
       Change the ``parent_id`` of any one row in the cycle.
   * - ``This import would leave tag n6 more than 6 levels deep.``
     - Move the tag, or one of the tags above it, higher in the hierarchy.

Finding the row that has an error
=================================

* ``Row N`` in the errors above is the Nth row of data in the file. The header
  line of a CSV file is not counted, so ``Row 4`` is line 5 of the
  spreadsheet. In a JSON file, ``Row 4`` is the fourth entry in the ``tags``
  list.
* Some errors begin with text such as ``Action error in 'create' (#7):``. The
  number after ``#`` is the position of a step in the list of changes. It is
  not a row number. Use the ``Row N`` that follows it.
* An error about an empty ``id`` or ``value`` in a CSV file, such as
  ``Empty 'id' field on the row 2``, counts the header line. Its row number
  is the line number in the spreadsheet.

.. seealso::
 

 :ref:`build-taxonomy-using-template` (how-to)

 :ref:`import-export-taxonomy` (how-to)

 :ref:`Update/Re-import a taxonomy` (how-to)

 :ref:`tag-ids-for-taxonomy-import` (concept)
 
 :ref:`Manage Permissions on a Taxonomy` (how-to)

 :ref:`add-tags-to-a-course` (how-to)

 :ref:`Add and delete tags on course content` (how-to)

 :ref:`create-flat-taxonomy` (how-to)

 

**Maintenance chart**

+--------------+-------------------------------+----------------+--------------------------------+
| Review Date  | Working Group Reviewer        |   Release      |Test situation                  |
+--------------+-------------------------------+----------------+--------------------------------+
| 07/07/2025   | Leira (Curricu.me)            | Sumac          | Pass                           |
+--------------+-------------------------------+----------------+--------------------------------+
| 2026-10-28   | Tammie Helmick (Unicon)       | Willow         | Pass                           |
+--------------+-------------------------------+----------------+--------------------------------+
