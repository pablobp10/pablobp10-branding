# Licenses — Usage guide and legal cases

Templates of common open source licenses. Copy the corresponding file to `LICENSE` in your repo and replace `{{YEAR}}` and `{{AUTHOR}}`.

## Quick comparison

| License | Type | Commercial | Share code | Patents | Ideal for |
|---|---|---|---|---|---|
| MIT | Permissive | Yes | No | No | Libraries, apps, max adoption |
| Apache 2.0 | Permissive | Yes | No | Yes | Projects with patents, enterprises |
| BSD 3-Clause | Permissive | Yes | No | No | Similar to MIT |
| GPL v3 | Strong copyleft | Yes (cond.) | Yes (derivatives) | Yes | Protect derivatives staying open |
| AGPL v3 | Strong copyleft (SaaS) | Yes (cond.) | Yes (incl. SaaS) | Yes | Web services / SaaS |
| LGPL v3 | Weak copyleft | Yes | Library only | Yes | Linked libraries |
| MPL 2.0 | File-level copyleft | Yes | Modified files only | Yes | Mixed code |
| Unlicense | Public domain | Yes | No | No | Total rights waiver |
| CC0 | Public domain | Yes | No | No | Data, content, not code |
| No license | All Rights Reserved | No | N/A | N/A | Visible but not usable code |

## Use cases and legal issues

### MIT
- **Use case**: most projects. Maximum simplicity and adoption.
- **Issue**: others can use your code in proprietary products without sharing changes.

### Apache 2.0
- **Use case**: enterprise projects or with patents. Protects against patent claims.
- **Issue**: longer; requires documenting changes. Incompatible with GPL v2 (compatible with GPL v3).

### GPL v3
- **Use case**: ensure derivatives and improvements stay open source.
- **Issue**: "virality" — any distributed derivative software must be GPL. May scare companies.

### AGPL v3
- **Use case**: SaaS and web services. Closes GPL loophole.
- **Issue**: very restrictive for companies. Many companies ban AGPL internally.

### BSD 3-Clause
- **Use case**: similar to MIT, with no-endorsement clause.
- **Issue**: the clause prevents using your name to promote derivatives without permission.

### Unlicense / CC0
- **Use case**: waive all rights. Maximum freedom for others.
- **Issue**: in some jurisdictions you cannot waive copyright (moral rights). CC0 is more legally robust. Some companies prefer explicit licenses (MIT) over public domain.

### No license (All Rights Reserved)
- **Use case**: visible code but not usable by others.
- **Issue**: GitHub allows viewing code, but legally no one can copy or use it. Causes confusion; many assume "public on GitHub = open source".

### Common legal issues (apply to all)

1. **No license included**: code defaults to all rights reserved. Others cannot legally use it.
2. **Mixing incompatible licenses**: combining GPL with proprietary code or MIT with AGPL can create conflicts.
3. **Contributions without CLA**: if you accept PRs without a license agreement, you may have problems changing license later.
4. **Dependencies with restrictive licenses**: your project inherits restrictions from its dependencies.
5. **Changing license**: requires permission from all contributors (unless you have a CLA).
6. **Using third-party code**: copying code without attribution violates licenses and may be plagiarism.

### Recommendations

- Always include a `LICENSE` file.
- Choose the license BEFORE accepting contributions.
- Use a CLA if you plan to change license in the future.
- Review your dependencies' licenses.
- For serious legal questions, consult an intellectual property lawyer.