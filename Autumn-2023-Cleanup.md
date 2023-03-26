# Autumn 2023 Cleanup

Maintaining repositories is important to keep the relevant otherwise they must be archived.

## Repository .github

- [ ]  Bump versions for Ansible Playbook CI

## Ansible Role

- [ ]  Drop Debian 10 (buster)
- [ ]  Drop tmpfs from ``molecyle/{debian,ubuntu}/molecule.yml``
- [ ]  All plays should be named. ansible-lint(name[play])
  - [ ]   ``tests/test.yml``
- [ ]  use FQCN for builtin module actions: ``apt``, ``yum``, ``package``
  - [ ]   ``molecule/resources/playbooks/prepare.yml``

## Molecule Images

None

## Open Items

- [ ]  ``ansible-lint`` should be installed for the Ansible Language Server to work correctly
- [ ]  integrate action [Dependancy Review](https://github.com/marketplace/actions/dependency-review) into workflows
  - [ ]  Create file ``OWNER/REPOSITORY/dependency-review-config.yml@master``
