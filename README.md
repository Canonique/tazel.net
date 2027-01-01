<!-- SPDX-FileCopyrightText: 2027 Canonique <contact@canonique.co> -->
<!-- SPDX-License-Identifier: AGPL-3.0-or-later -->

# tazel.net

The web sites of [Tazel](https://github.com/Canonique/tazel), one directory per host.

| Host | Directory | Content |
| --- | --- | --- |
| `schemas.tazel.net` | [schemas/](schemas/) | The JSON Schemas of Tazel's formats, each below the year and month in which it was written |

The site itself is still to come.

## schemas.tazel.net

| Address | Describes |
| --- | --- |
| <https://schemas.tazel.net/registry/2026/12/index.json> | The `index.json` of a package in a registry |
| <https://schemas.tazel.net/registry/2026/12/manifest.json> | The `manifest.json` of one version |

An address never changes its meaning. A change that breaks readers gets a new month, and the old address stays;
corrections and optional fields are made in place.

The schemas themselves are in [`schemas/` of Canonique/tazel](https://github.com/Canonique/tazel/tree/main/schemas),
where a test compares them with the code that reads and writes these files. This repository publishes them from the
`main` branch there and keeps no copy. Change a schema in that repository.

`schemas/deploy.sh` publishes them. It refuses a schema that does not name its own address and its license, swaps the
directory on the server at once, and keeps the one before for a rollback. `TAZEL` names a clone of Canonique/tazel; the
default is one beside this repository.

A change that breaks the format gets a new name, such as `registry-manifest-2.json`. What a published address says keeps
its meaning.

## License

AGPL-3.0-or-later (see [LICENSE.txt](LICENSE.txt)); Canonique's own code is also covered by the Canonique Patent Grant
1.1, see [PATENTS.md](PATENTS.md). The JSON Schemas that are published from Canonique/tazel are licensed under 0BSD.
