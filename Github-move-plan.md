# Format
* A task
* [PK] A task assigned to PK
* [DONE, PK] A completed task


# Decisions taken
* gitsvn is import method
* Tickets will be imported at same time as svn freeze
* qmcdev Assembla set to read only at same time
* Files will be added to tickets on a per request basis/by interested users
* Proposed freeze time is 2PM EST on WEDNESDAY 11th January.

# Prior to move
* [DONE, MD] Create QMCRobot user on github, add to QMCPACK organization
* [DONE, MD] Update ticket import script to set status of issues to closed/complete if completed in assembla
* [DONE, MD] Verify AFQMC code builds (or is disabled, as appropriate) with complex, mixed precision, and GPU
* [DONE, MD] Merge AFQMC to trunk after build verification fixed. Keep AFQMC disabled by default since not documented
* [DONE, PK] Identify current email addresses of as many previous contributors as possible
* [DONE, PK] Email all contributors – github email needed. Or no connection made on specified date. Mention citation paper in same email. https://app.assembla.com/spaces/ecp-qmcpack/wiki/Known_SVN_committers_for_GitHub_Transition
* [DONE, PK] Add active CMS & ECP contributors to QMCPACK organization, others as external collaborators
* [DONE, PK] Pick freeze date, email contributors
* [DONE, GL] Give/write specific "what to type" for basic "how to develop a feature" from QMCPACK develop on wiki
* [DONE, GL] Give/write specific "what to type" for basic "how to develop a feature" in private from QMCPACK develop on wiki
* [DONE, PK] Google groups announcement stating planned move
* [DONE, PK] Monitor final commits. Verify no breakage just prior to move.
* [DONE, PK] Export issues from assembla, give to MD.


# During move
* [DONE, PK] Set assembla to read only (most easily done via global permissions change for "member" users)
* [DONE, MD] Rewrite/update author list for gitsvn import
* [DONE, MD] Import svn trunk to github repo "QMCPACK", keep private
* [DONE, MD] Import full svn to github, keep private, label as "backup". Lock down as much as possible - "read only". (Has tools etc. that should be brought to main as needed).
* [DONE, MD] Import tickets from assembla with QMCRobot user
* [DONE, MD apart from GL as approver] Setup master and develop branches, set as protected in github. MD, PK, GL as approvers.
* [DONE, GL] Move development guide wiki pages to main QMCPACK repo wiki. Limit permissions on wiki to Organization members.
* [DONE, PK] Create teams for ECP, CMS, General to control access
* [DONE, PK] When move complete, set main QMCPACK repo as public

# Immediately after move
* [DONE, PK. MD] Check that contributions are showing as expected and assigned to contributors correctly.
* [DONE, PK, MD, GL, YL] Test pull request workflow is working as expected
* [DONE, NR, YL, PK] Update nightly/weekly scripts in tests/test_automation to use git repo
* [DONE, PK] Verify nightly/weeklies are working and reporting to cdash
* [DONE, MD] Update CMakeList to not use svn
* [MD] Update CMakeList and QMCMain.cpp to report git version info
* Set initial version numbers in QMCPLUSPLUS_VERSION_MAJOR, _MINOR, _PATCH in CMakeList
* [DONE, PK] Reassign tickets to github accounts
* Update manual to refer to github
* Update QMCPACK website (remove svn mirror references)
* [DONE, GL] Make "how to" wiki public+move to QMCPACK repo
* Email contributors ("we think it is working, ask for help if needed"). Reading the summary is not enough.
* Update manual section on contributions to refer to wiki pages for howtos, coding standards etc. 
* Google groups announcement

# Soon after move
* [PK] Update wiki to discuss goals of development workflow
* [PK] Make initial release
* [PK] Disable SVN mirror
* Continuous Integration (CI) via polling. Initially build checks for proposed pull requests on several configs/platforms.
* [GL] Clang-format the source