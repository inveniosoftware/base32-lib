..
   SPDX-FileCopyrightText: 2019 CERN.
   SPDX-FileCopyrightText: 2019 Northwestern University.
   SPDX-FileCopyrightText: 2026 TU Wien.
   SPDX-License-Identifier: MIT

Changes
=======

Version v1.1.2 (released 2026-12-11)

- fix(decode): remove hyphens before splitting off the checksum
    * ensure checksum uses 0-9 digits
- build: bump min required Python to 3.11

Version v1.1.1 (released 2026-07-16)

- chore(workflows): add missing PyPI publish workflow

Version v1.1.0 (released 2026-07-16)

- chore(setup): migrate from setuptools to hatchling
- chore(tests): align run-tests.sh with other packages
- chore(docs): align docs setup with other packages
- chore(tests): add "docs" extra to the test run
- chore(setup): set minimum python version to 3.8
- chore(distribution): exclude irrelevant files from distribution
- chore(licenses): update license headers to use SPDX
- modernize: remove obsolete dependencies and tooling (#12)

Version 1.0.2 (2020-05-07)

- Deprecate Python versions lower than 3.6.0. Now supporting 3.6.0 and 3.7.0.

Version 1.0.1 (2019-11-15)

- Enforce appropriate length of the encoded base32 strings.

Version 1.0.0 (2019-11-06)

- First public release.
