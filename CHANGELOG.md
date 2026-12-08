Changelog
=========

[1.14.1] - 2026-12-08
--------------------

### Other Changes

- chore: Hide long output from a task (#420)
- ci: bump github/codeql-action from 4.39.3 to 4.39.5 in the all-actions group (#421)

[1.14.0] - 2026-11-23
--------------------

### New Features

- feat: Add an option to ignore the SELinux module cache when installing a module (#388)
- feat: Argument spec implementation for selinux role (#391)
- feat: Add SLE16 support (#407)

### Bug Fixes

- fix: Fixing the pre-install checksum lookup with conditions and error handling (#394)
- fix: Reboot transactional systems when packages are staged but not live (#402)
- fix: report SELinux module changes in check mode (#408)

### Other Changes

- ci: no CI test by default - implement slash commands for CI tests [citest_skip] (#390)
- ci: ansible-test-milestone is now version 2.23 - update sanity ignore files (#392)
- ci: allow lsr org members to run ci tests (#393)
- ci: Run Dependabot monthly and group changes in a single PR (#400)
- ci: bump tox-lsr version 3.21.0, myrotvorets/set-commit-status-action, support leap-16.0 (#401)
- ci: use shared actions and lock workflow dependencies (#403)
- ci: use shared actions and lock workflow dependencies (#404)
- ci: Use order 10 for centos vault task so that it runs first (#405)
- test: check invalid inputs for correct error message (#406)
- docs: add AI policy; update setup-python, codeql actions (#409)
- ci: retry centos vault repo failures using new package_retry yum/dnf plugin (#410)
- docs: tag markdown plain text blocks correctly (#411)
- ci: Use a fixed 5 minute backoff for CentOS vault repos (#412)
- ci: support Fedora 45, Ansible 2.22; drop Fedora 43 (#413)
- ci: use ubuntu 24.04 for test envs that use py39 (#414)
- ci: use ubuntu 26.04 with podman 5.x and disable apparmor restriction (#415)
- docs: add AGENTS.md with shared developer conventions from .github (#416)
- docs: remove extra blank lines from .coderabbit.yaml (#417)
- ci: update tox-lsr for support for tests/module_utils (#418)

[1.13.1] - 2026-09-17
--------------------

### Bug Fixes

- fix: Vendor ansible-2.9-compatible SELinux modules (#374)
- fix: Select SELinux modules by managed node python version (#377)
- fix: Move SELinux module calls to shared include task files (#387)

### Other Changes

- ci: use commit hash for github action, add persist-credentials false [citest_skip] (#371)
- ci: refactor build_docs so that pandoc runs in isolated read-only job [citest_skip] (#372)
- ci: use exact match for systemroller instead of contains [citest_skip] (#373)
- ci(build_docs): fix pandoc container syntax [citest_skip] (#376)
- ci: [citest_skip] bump github/codeql-action/autobuild from 4.37.4 to 4.37.9 (#378)
- ci: [citest_skip] bump myrotvorets/set-commit-status-action from 2774e1f040c82ed70a76b4b5cd53bb11ffaedd0a to c0f880c99d91381c6fdb97726f03feb8004409b4 (#379)
- ci: [citest_skip] bump codespell-project/actions-codespell from 2.1 to 2.2 (#380)
- ci: [citest_skip] bump github/codeql-action/analyze from 4.37.4 to 4.37.9 (#381)
- ci: [citest_skip] bump actions/download-artifact from 7.0.0 to 8.0.1 (#382)
- refactor: Relax collection constraints, gate vendored modules by python version, update ci versions [citest_skip] (#383)
- ci: do not run ci tests by default, require citest comment or label [citest_skip] (#384)
- ci: replace weekly_ci with periodic_ci, stagger schedules [citest_skip] (#385)
- ci: update status when action triggered by issue comment (#386)

[1.13.0] - 2026-08-06
--------------------

### New Features

- feat: Write roles fingerprints to /var/log/sysroles.jsonl [citest_skip] (#369)

### Other Changes

- ci: bump codecov/codecov-action from 6 to 7 (#357)
- ci: bump actions/checkout from 6 to 7 (#358)
- ci: Use our own pr_title_lint.py instead of NPM commitlint [citest_skip] (#359)
- ci: bump tox-lsr version to 3.20.0 to fix tox 4.58 api breakage [citest_skip] (#362)
- ci: Add support for Fedora 44 and drop Fedora 42 - use ansible-core 2.21 [citest_skip] (#364)
- ci: bump github/codeql-action from 4 to 4.37.3 (#365)
- ci: bump actions/setup-python from 6 to 7 (#366)
- ci: ensure dependabot updates do not invoke ci tests [citest_skip] (#367)
- ci: [citest_skip] bump github/codeql-action from 4.37.3 to 4.37.4 (#368)

[1.12.2] - 2026-06-24
--------------------

### Bug Fixes

- fix: ensure policy modules are loaded before they can be referenced (#354)

### Other Changes

- refactor: use ansible.posix 2.1.X for EL7 compatibility [citest_skip] (#350)
- ci: Add config file for CodeRabbit with custom rules (#351)
- ci: Skip reviews for PRs with [citest_skip] in the title (#353)
- test: remove unused files [citest_skip] (#355)

[1.12.1] - 2026-05-07
--------------------

### Bug Fixes

- fix: add verbosity-based no_log to facts modules (#348)

### Other Changes

- ci: bump actions/github-script from 8 to 9 (#347)

[1.12.0] - 2026-04-28
--------------------

### New Features

- feat: add role fingerprints to syslog (#345)

### Other Changes

- ci: bump actions/upload-artifact from 6 to 7 (#334)
- ci: tox-lsr 3.17.0 - container test improvements, use ansible 2.20 for fedora 43 [citest_skip] (#336)
- ci: tox-lsr 3.17.1 - previous update broke container tests, this fixes them [citest_skip] (#337)
- test: ensure role gathers the facts it uses by having test clear_facts before include_role (#338)
- ci: fix yum repos to use devel site instead of old site name [citest_skip] (#340)
- ci: use codecov @v6 [citest_skip] (#341)
- ci: update header for run_role_with_clear_facts [citest_skip] (#342)
- ci: Comply with Ansible partner certification checking [citest_skip] (#343)
- ci: ansible-lint requires dependencies to be installed [citest_skip] (#344)

[1.11.1] - 2026-02-18
--------------------

### Bug Fixes

- fix: when does not prevent template expansion in name with import_role (#331)

### Other Changes

- ci: tox-lsr version 3.15.0 [citest_skip] (#328)
- ci: Add Fedora 43, remove Fedora 41 from Testing Farm CI (#329)
- ci: Ansible version must be string, not float [citest_skip] (#332)

[1.11.0] - 2026-02-09
--------------------

### New Features

- feat: Add support for DCCP and SCTP protocols to selinux_port (#325)

### Other Changes

- ci: use ANSIBLE_INJECT_FACT_VARS=false by default for testing (#319)
- ci: bump ansible/ansible-lint from 25 to 26 (#321)
- ci: skip most CI checks if title contains citest skip [citest_skip] (#322)
- ci: ansible-lint - remove .collection directory from converted collection [citest_skip] (#323)
- test: ensure dccp and sctp tests fails properly on el7 (#326)

[1.10.6] - 2026-01-06
--------------------

### Other Changes

- ci: bump actions/checkout from 5 to 6 (#314)
- ci: add qemu tests for Fedora 43, drop Fedora 41 (#315)
- ci: bump actions/upload-artifact from 5 to 6 (#316)
- refactor: handle INJECT_FACTS_AS_VARS=false by using ansible_facts instead (#317)

[1.10.5] - 2025-11-17
--------------------

### Bug Fixes

- fix: cannot use community-general version 12 - no py27 and py36 support (#312)

### Other Changes

- ci: bump actions/checkout from 4 to 5 (#296)
- ci: rollout several recent changes to CI testing (#298)
- ci: support openSUSE Leap in qemu/kvm test matrix (#299)
- ci: use the new epel feature to enable EPEL for testing farm (#300)
- ci: use tox-lsr 3.12.0 for osbuild_config.yml feature (#302)
- ci: use JSON format for __bootc_validation (#303)
- ci: bump actions/setup-python from 5 to 6 (#305)
- ci: bump actions/github-script from 7 to 8 (#306)
- ci: bump actions/upload-artifact from 4 to 5 (#307)
- ci: bump github/codeql-action from 3 to 4 (#308)
- ci: use versioned upload-artifact instead of master; bump codeql-action to v4; bump upload-artifact to v5 (#309)
- ci: bump tox-lsr to 3.13.0 (#310)
- ci: bump tox-lsr to 3.14.0 - this moves standard-inventory-qcow2 to tox-lsr (#311)

[1.10.4] - 2025-08-18
--------------------

### Other Changes

- test: restore selinux config file in proper context (#294)

[1.10.3] - 2025-07-24
--------------------

### Other Changes

- test: ensure disabled selinux test restores system state (#292)

[1.10.2] - 2025-07-15
--------------------

### Bug Fixes

- fix: tempdir path not defined in check mode; __selinux_item.path may be undefined (#289)

[1.10.1] - 2025-06-25
--------------------

### Other Changes

- test: use daemons_use_tcp_wrapper for seboolean tests (#285)

[1.10.0] - 2025-06-23
--------------------

### New Features

- feat: Support selinux_fcontexts during bootc builds (#283)
- feat: Support selinux_modules during bootc builds (#284)

[1.9.0] - 2025-06-16
--------------------

### New Features

- feat: Partially support this role in container builds (#277)

### Other Changes

- ci: Add support for bootc end-to-end validation tests (#278)
- tests: Add bootc end-to-end test (#279)
- ci: Use ansible 2.19 for fedora 42 testing; support python 3.13 (#280)
- refactor: Ansible 2.19 support (#281)

[1.8.3] - 2025-05-30
--------------------

### Bug Fixes

- fix: Set the kernel command line selinux parameter correctly when changing selinux state (#275)

### Other Changes

- ci: ansible-plugin-scan is disabled for now (#259)
- ci: bump ansible-lint to v25; provide collection requirements for ansible-lint (#262)
- ci: Check spelling with codespell (#263)
- ci: Add test plan that runs CI tests and customize it for each role (#264)
- ci: In test plans, prefix all relate variables with SR_ (#265)
- ci: Fix bug with ARTIFACTS_URL after prefixing with SR_ (#266)
- ci: several changes related to new qemu test, ansible-lint, python versions, ubuntu versions (#267)
- ci: use tox-lsr 3.6.0; improve qemu test logging (#268)
- ci: skip storage scsi, nvme tests in github qemu ci (#269)
- ci: bump sclorg/testing-farm-as-github-action from 3 to 4 (#270)
- ci: bump tox-lsr to 3.8.0; rename qemu/kvm tests (#272)
- ci: Add Fedora 42; use tox-lsr 3.9.0; use lsr-report-errors for qemu tests (#273)

[1.8.2] - 2025-01-09
--------------------

### Other Changes

- ci: bump codecov/codecov-action from 4 to 5 (#255)
- ci: Use Fedora 41, drop Fedora 39 (#256)
- ci: Use Fedora 41, drop Fedora 39 - part two (#257)

[1.8.1] - 2024-10-30
--------------------

### Other Changes

- ci: Add tft plan and workflow (#243)
- ci: Update fmf plan to add a separate job to prepare managed nodes (#245)
- ci: bump sclorg/testing-farm-as-github-action from 2 to 3 (#246)
- ci: Add workflow for ci_test bad, use remote fmf plan (#247)
- ci: Fix missing slash in ARTIFACTS_URL (#248)
- ci: Add tags to TF workflow, allow more [citest bad] formats (#249)
- ci: ansible-test action now requires ansible-core version (#250)
- ci: add YAML header to github action workflow files (#251)
- refactor: Use vars/RedHat_N.yml symlink for CentOS, Rocky, Alma wherever possible (#253)

[1.8.0] - 2024-07-23
--------------------

### New Features

- feat: add support for transactional update (#241)

[1.7.7] - 2024-07-02
--------------------

### Bug Fixes

- fix: add support for EL10 (#239)

### Other Changes

- ci: ansible-lint action now requires absolute directory (#238)

[1.7.6] - 2024-06-11
--------------------

### Other Changes

- ci: use tox-lsr 3.3.0 which uses ansible-test 2.17 (#233)
- ci: tox-lsr 3.4.0 - fix py27 tests; move other checks to py310 (#235)
- ci: Add supported_ansible_also to .ansible-lint (#236)

[1.7.5] - 2024-04-04
--------------------

### Other Changes

- ci: bump ansible/ansible-lint from 6 to 24 (#230)
- ci: bump mathieudutour/github-tag-action from 6.1 to 6.2 (#231)

[1.7.4] - 2024-02-14
--------------------

### Other Changes

- ci: bump codecov/codecov-action from 3 to 4 (#226)
- ci: fix python unit test - copy pytest config to tests/unit (#227)
- test: Add python_version to test facts gather ansible_python_version (#228)

[1.7.3] - 2024-01-16
--------------------

### Other Changes

- ci: bump actions/setup-python from 4 to 5 (#221)
- ci: bump github/codeql-action from 2 to 3 (#222)
- ci: support ansible-lint and ansible-test 2.16 (#223)
- ci: Use supported ansible-lint action; run ansible-lint against the collection (#224)

[1.7.2] - 2023-12-08
--------------------

### Bug Fixes

- fix: no longer use "item" as a loop variable (#217)
- fix: Print an error message when module to be created doesn't exist (#218)

### Other Changes

- ci: bump actions/github-script from 6 to 7 (#214)
- refactor: get_ostree_data.sh use env shebang - remove from .sanity* (#215)
- docs: Update docs to use yaml style when defining vars (#219)

[1.7.1] - 2023-11-22
--------------------

### Bug Fixes

- fix: fix ansible-lint issues (#210)

### Other Changes

- docs: Add example playbook and "readme" for confined users (#184)
- test: skip tests_modifications_with_selinux_disabled on EL6 (#211)
- refactor: improve support for ostree systems (#212)

[1.7.0] - 2023-10-26
--------------------

### New Features

- feat: support for ostree systems (#206)

[1.6.5] - 2023-10-23
--------------------

### Bug Fixes

- fix: Use `ignore_selinux_state` module option (#194)

### Other Changes

- Bump actions/checkout from 3 to 4 (#197)
- test: Add modifications in SELinux disabled mode (#201)
- ci: ensure dependabot git commit message conforms to commitlint (#202)
- ci: use dump_packages.py callback to get packages used by role (#204)
- ci: tox-lsr version 3.1.1 (#207)

[1.6.4] - 2023-09-26
--------------------

### Bug Fixes

- fix: make role work again on Suse - not officially supported (#195)

[1.6.3] - 2023-09-19
--------------------

### Other Changes

- refactor: use primary package names instead of aliases (#192)

[1.6.2] - 2023-09-07
--------------------

### Other Changes

- ci: Add markdownlint, test_converting_readme, and build_docs workflows (#182)

  - markdownlint runs against README.md to avoid any issues with
    converting it to HTML
  - test_converting_readme converts README.md > HTML and uploads this test
    artifact to ensure that conversion works fine
  - build_docs converts README.md > HTML and pushes the result to the
    docs branch to publish dosc to GitHub pages site.
  - Fix markdown issues in README.md
  
  Signed-off-by: Sergei Petrosian <spetrosi@redhat.com>

- docs: Fix highlighting for code blocks to look nice (#183)

  For given code blocks yaml looks nicer, json marks some parts as errors.

- docs: Make badges consistent, run markdownlint on all .md files (#185)

  - Consistently generate badges for GH workflows in README RHELPLAN-146921
  - Run markdownlint on all .md files
  - Add custom-woke-action if not used already
  - Rename woke action to Woke for a pretty badge
  
  Signed-off-by: Sergei Petrosian <spetrosi@redhat.com>

- ci: Remove badges from README.md prior to converting to HTML (#186)

  - Remove thematic break after badges
  - Remove badges from README.md prior to converting to HTML
  
  Signed-off-by: Sergei Petrosian <spetrosi@redhat.com>

[1.6.1] - 2023-07-19
--------------------

### Bug Fixes

- fix: facts being gathered unnecessarily (#180)

### Other Changes

- ci: Add pull request template and run commitlint on PR title only (#175)
- ci: Rename commitlint to PR title Lint, echo PR titles from env var (#176)
- ci: fix python 2.7 CI tests by manually installing python2.7 package (#177)
- ci: ansible-lint - ignore var-naming[no-role-prefix] (#178)
- refactor: ansible-lint - vars cannot be reserved names (#179)

[1.6.0] - 2023-05-26
--------------------

### New Features

- feat: Use `restorecon -T 0` on Fedora and RHEL > 8

### Other Changes

- docs: Consistent contributing.md for all roles - allow role specific contributing.md section
- docs: add Collection requirements section to README
- test: Add basic selinux_restore_dirs test

[1.5.9] - 2023-04-27
--------------------

### Other Changes

- test: ensure the test works with ANSIBLE_GATHERING=explicit
- ci: Add commitlint GitHub action to ensure conventional commits with feedback

[1.5.8] - 2023-04-13
--------------------

### Other Changes

- ansible-lint - use changed_when for conditional tasks (#163)

[1.5.7] - 2023-04-06
--------------------

### Other Changes

- s/restoreconf/restorecon/ (#160)
- Add README-ansible.md to refer Ansible intro page on linux-system-roles.github.io (#161)

[1.5.6] - 2023-02-09
--------------------

### New Features

- none

### Bug Fixes

- use fileglob to lookup selinux module file - idempotency support (#155)

### Other Changes

- none

[1.5.5] - 2023-02-08
--------------------

### New Features

- none

### Bug Fixes

- Use stat on localhost with become: false for module idempotency (#152)

### Other Changes

- none

[1.5.4] - 2023-02-03
--------------------

### New Features

- none

### Bug Fixes

- Fix idempotency - Use lookup file + sha256 to get hash of local policy file

### Other Changes

- none

[1.5.3] - 2023-02-02
--------------------

### New Features

- none

### Bug Fixes

- Use selinux facts to compare module checksums before copying to a node (#144)

### Other Changes

- do not use 'become' in tests, examples (#145)

[1.5.2] - 2023-01-26
--------------------

### New Features

- none

### Bug Fixes

- Rewrite selinux_load_module.yml to use local_semodule  (#135)

This makes module management idempotent on Fedora, and EL 8.6
and later.

### Other Changes

- none

[1.5.1] - 2023-01-24
--------------------

### New Features

- none

### Bug Fixes

- ansible-lint 6.x fixes (#132)

### Other Changes

- Add check for non-inclusive language (#131)
- cleanup non-inclusive words.
- ensure semanage present on EL7 tests; fix jinja spacing, quoting (#139)

[1.5.0] - 2022-09-19
--------------------

### New Features

- add 'local' parameter to seport (#124)

`community.general.seport` has recently added the `local` parameter
which is now supported by the role.

- `local: true`:
  * `state: present` enforces change to be made even though the
    port mapping could already exists in built in policy
  * `state: absent` would remove only local modification and would not
    try to remove builtin mapping.

The role vendors-in the seport module as `local_seport`, because otherwise
it is too difficult to support both Ansible 2.9 and ansible-core.  We will
revisit this when Ansible 2.9 is EOL.

### Bug Fixes

- none

### Other Changes

- add test for fcontext seuser and selevel (#120)

[1.4.0] - 2022-07-28
--------------------

### New Features

- Added setting of seuser and selevel for completeness (#108)

Added setting of seuser and selevel for completeness
See Issue #106 "RFE: Support for setting seuser in selinux_fcontexts"
https://github.com/linux-system-roles/selinux/issues/106

Added explanation of seuser and selevel parameters

Added -F flag to restorecon to force reset
See "man restorecon" for more detail on -F flag

Authored-by: Benjamin Blasco <bblasco@redhat.com>

### Bug Fixes

- none

### Other Changes

- changelog_to_tag action - github action ansible test improvements

- Use GITHUB_REF_NAME as name of push branch; fix error in branch detection [citest skip] (#118)

We need to get the name of the branch to which CHANGELOG.md was pushed.

Signed-off-by: Rich Megginson <rmeggins@redhat.com>

[1.3.7] - 2022-07-19
--------------------

### New Features

- none

### Bug Fixes

- none

### Other Changes

- make all tests work with gather_facts: false (#111)

Ensure all tests work if using ANSIBLE_GATHERING=explicit

- make min_ansible_version a string in meta/main.yml (#112)

The Ansible developers say that `min_ansible_version` in meta/main.yml
must be a `string` value like `"2.9"`, not a `float` value like `2.9`.

- Add CHANGELOG.md (#113)

[1.3.6] - 2022-05-06
--------------------

### New Features

- none

### Bug Fixes

- none

### Other Changes

- Use meta/collection-requirements.yml for collection dependencies
- bump tox-lsr version to 2.11.0; remove py37; add py310

[1.3.5] - 2022-04-14
--------------------

### New Features

- support gather\_facts: false; support setup-snapshot.yml

### Bug Fixes

- none

### Other Changes

- bump tox-lsr version to 2.10.1

[1.3.4] - 2022-01-10
--------------------

### New Features

- none

### Bug Fixes

- none

### Other Changes

- bump tox-lsr version to 2.8.3
- change recursive role symlink to individual role dir symlinks

[1.3.3] - 2021-11-08
--------------------

### New Features

- support python 39, ansible-core 2.12, ansible-plugin-scan

### Bug Fixes

- fix ansible-lint issues

### Other Changes

- update tox-lsr version to 2.7.1
- Add meta/requirements.yml; support ansible-core 2.11

[1.3.2] - 2021-10-05
--------------------

### New Features

- none

### Bug Fixes

- Fix version comparisons for ansible\_distribution\_major\_version

### Other Changes

- none

[1.3.1] - 2021-10-04
--------------------

### New Features

- Improve README
- Add support for Rocky Linux 8

### Bug Fixes

- none

### Other Changes

- use tox-lsr version 2.5.1
- use apt-get install -y

[1.3.0] - 2021-08-10
--------------------

### New Features

- Drop support for Ansible 2.8 by bumping the Ansible version to 2.9

### Bug Fixes

- none

### Other Changes

- Clean up Ansible 2.8 CI configuration entries

[1.2.3] - 2021-06-01
--------------------

### New Features

- Update semanage task to not specify Fedora since it also runs on RHEL/CentOS 8

### Bug Fixes

- none

### Other Changes

- none

[1.2.2] - 2021-05-06
--------------------

### New Features

- use lazy unmount to fix umount: target is busy
- move example playbook to examples/ directory
- use reboot module; ansible 2.8
- Drop selogin module

### Bug Fixes

- tag problematic tests; fix wording; fix formatting
- Fix issues found by - linters - enable all tests on all repos - remove suppressions
- Fix ansible-test errors

### Other Changes

- Remove python-26 environment from tox testing
- update to tox-lsr 2.4.0 - add support for ansible-test with docker
- Add a note to each module Doc to indicate it is private
- use tox-lsr 2.2.1
- CI: Add support for RHEL-9

[1.2.1] - 2021-02-11
--------------------

### New Features

- none

### Bug Fixes

- fix incorrect default value \(there is no variable named "present"\)
- Fix centos6 repos; use standard centos images; add centos8

### Other Changes

- use tox-lsr 2.2.0
- use molecule v3, drop v2 - use tox-lsr 2.1.2
- remove ansible 2.7 support from molecule
- Add explaining comments to selinux-playbook.yml
- use tox for ansible-lint instead of molecule
- use new tox-lsr plugin
- use github actions instead of travis

[1.2.0] - 2020-11-20
--------------------

### New Features

- Add ability to manage SELinux modules on multiple machines

### Bug Fixes

- none

### Other Changes

- none

[1.1.1] - 2020-10-14
--------------------

### New Features

- none

### Bug Fixes

- none

### Other Changes

- lock ansible-lint version at 4.3.5; suppress role name lint warning
- sync collections related changes from template to selinux role
- collections prep - use FQRN

[1.1.0] - 2020-08-12
--------------------

### New Features

- none

### Bug Fixes

- Fix yamllint errors
- Fix typo, older ansible did not care, but 2.7 does.

### Other Changes

- Synchronize files from linux-system-roles/template
- sync with latest template including shellcheck
- use molecule v2
- List all variables in defaults.
- Configure Molecule and Travis CI
- Add test running the role with default parameters
- Move defaults to defaults/main.yml

[1.0.0] - 2018-08-21
--------------------

### Initial Release
