# About this build

This documentation was built on **2026-12-24 01:04 UTC** from commit 139a3f3 on branch master, for **dol_cookbook 0.1.10** (from pyproject.toml).

#### WARNING
The documentation and the package may be misaligned:

- The documented version (0.1.10) is behind the latest release on PyPI (0.1.11): `pip install dol_cookbook` gives newer code than these docs describe.

## Source

|                     |                                          |
|---------------------|------------------------------------------|
| Commit              | 139a3f337fed30040966a3437f101982ff66473a |
| Branch              | master                                   |
| Tags at this commit | none                                     |
| Working tree        | clean                                    |
| Remote              | https://github.com/i2mint/dol_cookbook   |

## Continuous integration

|              |                                                                               |
|--------------|-------------------------------------------------------------------------------|
| Repository   | i2mint/dol_cookbook                                                           |
| Run          | 51478672617                                                                   |
| Ref          | refs/heads/master                                                             |
| Event commit | 139a3f337fed30040966a3437f101982ff66473a (in the history of the built commit) |

## Tools

|          |         |
|----------|---------|
| epythet  | 0.2.32  |
| Sphinx   | 9.1.1   |
| docutils | 0.22.4  |
| Python   | 3.12.16 |

## Configuration as resolved

|               |                           |
|---------------|---------------------------|
| theme         | auto (Sphinx theme furo)  |
| accent        | #7f3879                   |
| api_generator | autosummary               |
| ignore        | tests/, scrap/, examples/ |
| agent_outputs | true                      |
| aggregates    | md                        |
| ai_artifacts  | true                      |

## Package on PyPI

Latest release: 0.1.11, newer than the documented version (0.1.10).

## Reproduce

```bash
git clone https://github.com/i2mint/dol_cookbook && cd dol_cookbook
git checkout 139a3f337fed30040966a3437f101982ff66473a
pip install "epythet==0.2.32"
epythet quickstart . --ignore tests/ scrap/ examples/
```

The same data, for machines: build_info.json (schema version 1).
