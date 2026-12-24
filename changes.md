# Change log for the Manual grading by student quiz report

## Changes in 2.0

* This version works with Moodle 5.2 and 5.3.
* In Moodle 5.3, the report shows the new report selector and group selector bar above the list of attempts.
* The report checks access through `has_permission()`, which the Moodle 5.3 quiz report web service also calls.
* Student names are shown as first name and last name, with sorting and initials bars like the standard quiz reports.
* Faster on quizzes with many attempts.
* Fixed the 'grade all' count, and errors when a quiz contains description questions.
* The OU confirmation code now gets module variants from the OU-only local_oudataload plugin, when it is installed,
  instead of from variant groups. The plugin no longer requires local_oudataload.
* The unsaved changes warning on the grading page uses the current JavaScript module instead of the YUI one.
* Updated for the renamed quiz classes in Moodle 4.2, and for the current coding standards.
* CI updated to test against Moodle 5.2 and 5.3.


## Changes in 1.9

* This version works with Moodle 4.0.
* Now shows the automatic grading and feedback, where applicable, to help the person grading.
* Now integrates with form-change-checker, so you don't lose unsaved data.
* Display user identity information, including custom profile fields (based on the standard capabilities).
* Prevent out-of-memory errors on large courses.
* Correctly handle separate groups, when the user is not in any groups.
* Some additional code-changes related to OU-specific features.


## Changes in 1.8

* Fix capability checks when showing a link to the review page.


## Changes in 1.7

* Moodle 3.9 compatibility.
* Small OU-specific change for quiz_answersheets plugin.


## Changes in 1.6

* Fix Behat for Moodle 3.6.


## Changes in 1.5

* Privacy API implementation.
* Fix some coding style.
* Due to privacy API support, this version now only works in Moodle 3.4+
  For older Moodles, you will need to use a previous version of this plugin.


## 1.4 and before

Changes were not documented.
