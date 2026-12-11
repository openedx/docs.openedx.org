.. _about-competency-status:

About a Learner's Competency Status
###################################

.. tags:: educator, concept

Course authors can associate competencies with graded subsections only, not with
courses, sections, units, or components. Once a competency is associated with a
graded subsection, the Open edX platform tracks each learner's progress toward
that competency. This is called the learner's competency status.

The platform updates the status automatically when a grade is saved for an
associated subsection. No additional setup is required.

.. note::

   The platform calculates and stores competency status, but it is not yet
   displayed in Studio or to learners.

Status Values
*************

A learner's status for a competency is one of the following values.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Status
     - Meaning
   * - Demonstrated
     - The learner has met the requirements for the competency.
   * - Attempted but not demonstrated
     - The learner has received a grade for the subsection but has not met the
       criteria. This status applies only to criteria and rule groups, not to
       competencies.
   * - Partially attempted
     - The learner has a status for at least one associated subsection but has
       not yet met the requirements for the competency.

A learner has no status for a competency until a grade is saved for a
subsection associated with it.

How a Grade Becomes a Status
****************************

A competency criterion links a competency to a graded subsection and defines
the score a learner needs to achieve, such as 75% or higher. When a grade is
saved for that subsection, the platform checks whether it meets the criterion.

* If the grade meets the criterion, the learner's status for that criterion is
  **Demonstrated**.
* If the grade does not meet the criterion, the status is **Attempted but not
  demonstrated**.

Grades corrected by staff or entered manually in the gradebook are evaluated
in the same way as grades earned by the learner. A subsection with no graded
points available produces no status for the learner.

After the grade is saved, the platform uses the criterion statuses to determine
the status of each rule group and the competency itself.

How Rule Groups Combine
***********************

A rule group contains criteria, other rule groups, or both. It defines how many
of those items a learner must demonstrate. In Studio, a group that reads "By
completing all of the following" requires every item in the group. A group that
reads "By completing any of the following" requires at least one item.

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - Group type
     - Demonstrated when
     - Attempted but not demonstrated when
   * - All of the following
     - Every item in the group is demonstrated.
     - Any item in the group is attempted but not demonstrated.
   * - Any of the following
     - At least one item in the group is demonstrated.
     - Every item in the group is attempted but not demonstrated.

For either group type, the status is **Partially attempted** when at least one
item has a status but neither condition in the table is met. For example, if
a learner demonstrates one item in an "All of the following" group and has
not received a grade for the other item, the group is partially attempted.

A group has no status until at least one of its items has a status.

A competency inherits the status of its top-level rule group, with one
exception. If the group is **Attempted but not demonstrated**, the competency
is recorded as **Partially attempted**.

Competencies With Sub-Competencies
**********************************

A competency may contain sub-competencies within a taxonomy. The status of a
parent competency is **Demonstrated** when either of the following is true.

* The learner has demonstrated the rules attached directly to the parent competency.
* The learner has demonstrated every sub-competency directly beneath it.

A parent competency is **Partially attempted** when the learner has a status for
the parent's own rules or for at least one sub-competency, and neither condition
above is met.

Statuses Only Go Up
*******************

Once a learner achieves a status, it can improve but cannot be lowered. For
example, a learner who has demonstrated a criterion keeps that status even if
a later grade for the same subsection is lower. Changes to competency criteria
also do not lower a status the learner has already achieved.

Archived Criteria
*****************

When a course author removes a criterion or rule group, the platform checks
whether any learners have a status for it. If none do, the item is deleted.
Otherwise, it is archived to preserve the existing statuses.

Archived criteria and rule groups are excluded from future status calculations.
Learners are no longer required to meet those rules, but any statuses they
previously achieved are retained.

Archiving a rule does not automatically change existing statuses. The platform
recalculates a learner's statuses only when a subsequent grade raises the
status of a related criterion. Saving the same grade again does not trigger
a recalculation. As with other status updates, a recalculation can only raise
a status.

If all rules for a competency are archived, the platform does not record a new
status for that competency. If all rules for a sub-competency are archived,
the learner cannot demonstrate that sub-competency. In this case, the learner
can demonstrate the parent competency only by meeting its own rules.

.. seealso::

   :ref:`about-competency-status-reference` (reference)


**Maintenance chart**

+--------------+-------------------------------+----------------+--------------------------------+
| Review Date  | Working Group Reviewer        |   Release      |Test situation                  |
+--------------+-------------------------------+----------------+--------------------------------+
|              |                               |                |                                |
+--------------+-------------------------------+----------------+--------------------------------+
