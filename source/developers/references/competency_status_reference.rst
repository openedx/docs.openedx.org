.. _about-competency-status-reference:

Competency Status Recording Reference
#####################################

.. tags:: developer, site operator, reference

This reference describes how the Open edX platform records and updates
competency statuses when grades are saved. For an explanation of the status
values and how they are calculated, see :ref:`about-competency-status`.

Where the Code Lives
********************

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Component
     - Role
   * - ``openedx-core``, ``cbe`` applet
     - Evaluates criteria, stores statuses, and calculates statuses higher in
       the competency hierarchy.
   * - ``openedx-platform``, ``lms.djangoapps.grades``
     - Calls the criterion evaluation function when a subsection grade is saved
       and queues the rollup after the transaction commits.

What Happens When a Grade Is Saved
**********************************

1. The Open edX platform saves the subsection grade.
2. Within the same database transaction, the platform calls
   ``record_graded_object_statuses`` to evaluate each criterion associated with
   the subsection and store the learner's criterion status. This applies to
   both individual and bulk grade updates. If the criterion status cannot be
   saved, the grade is not saved either.
3. After the transaction commits, the platform queues the Celery task
   ``roll_up_competency_statuses_for_user``.
4. The task calls ``roll_up_competency_statuses`` to recalculate statuses,
   starting with the criteria groups up to the root group, followed by the
   competency and its parent competencies.

The rollup is queued only when a saved grade creates a new criterion status
or raises an existing one. Saving the same grade again does not trigger a
rollup.

If the rollup task cannot be queued, the platform logs an error containing the
user ID and object IDs. The grade and criterion statuses remain saved. The
rule group and competency statuses are updated the next time a grade creates
or raises a criterion status for the same competency.

Subsections that have no criteria attached are not affected.

Status Storage
**************

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Level
     - Values stored
   * - Criterion
     - Demonstrated, Attempted but not demonstrated
   * - Criteria group
     - Demonstrated, Attempted but not demonstrated, Partially attempted
   * - Competency
     - Demonstrated, Partially attempted

A stored status can only be updated to a higher status. The database compares
the rank of the new status with the existing one to prevent concurrent grade
updates from lowering a status. If a learner has no status for an item, no
corresponding row exists in the database.

Configuration
*************

Competency status tracking is always enabled and cannot be disabled. The
platform automatically calculates statuses for competencies associated with
graded subsections.

Not Yet Available
*****************

The following features are planned but are not available in the current release.

* An operator command that recomputes learner statuses on request.
* An API endpoint that returns a learner's competency statuses for a course.

This page will be updated when they are released.

.. seealso::

   :ref:`about-competency-status` (concept)


**Maintenance chart**

+--------------+-------------------------------+----------------+--------------------------------+
| Review Date  | Working Group Reviewer        |   Release      |Test situation                  |
+--------------+-------------------------------+----------------+--------------------------------+
|              |                               |                |                                |
+--------------+-------------------------------+----------------+--------------------------------+
