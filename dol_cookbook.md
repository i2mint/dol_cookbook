> built 2026-12-24 01:04 UTC from 139a3f3 (master) · dol_cookbook 0.1.10. Details: build_info.json

# index.html.md

# dol_cookbook

Worked recipes for [dol](https://github.com/i2mint/dol), the data-object-layer toolkit. Every recipe is a module whose docstring is runnable doctest, so CI verifies it.

To install: `pip install dol_cookbook`

## Recipes

- `dol_cookbook.recipe_copy_between_backends`: copy between a pickle backend and a gzipped-csv backend through wrapped stores.
- `dol_cookbook.recipe_filter_keys`: show only some keys (`filt_iter`).
- `dol_cookbook.recipe_translate_keys`: friendly keys over awkward ones (`wrap_kvs`, `KeyCodecs`).
- `dol_cookbook.recipe_json_values`: values stored as JSON text (`ValueCodecs`).
- `dol_cookbook.recipe_files_as_text`: a folder as a `{filename: text}` mapping (`Files`, `TextFiles`).
- `dol_cookbook.recipe_cached_keys`: list a slow store once (`cached_keys`).
- `dol_cookbook.pipes`: useful `Pipe` compositions, such as `get_rows_iterator` for DataFrames.

Read a recipe in the source, or in a Python session: `import dol_cookbook.recipe_filter_keys as r; help(r)`.


# api.html.md

# API reference

| [`dol_cookbook`](_autosummary/dol_cookbook.html.md#module-dol_cookbook)   | Cookbook for DOLs.   |
|-------------------------------------------------------------------------------------|----------------------|


# _autosummary/dol_cookbook.html.md

# dol_cookbook

Cookbook for DOLs.

### Modules

| [`pipes`](_autosummary/dol_cookbook.pipes.html.md#module-dol_cookbook.pipes)                                               | A bunch of useful function compositions (Pipe instances)           |
|--------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| [`recipe_cached_keys`](_autosummary/dol_cookbook.recipe_cached_keys.html.md#module-dol_cookbook.recipe_cached_keys)                     | Recipe: avoid re-listing a slow store.                             |
| [`recipe_copy_between_backends`](_autosummary/dol_cookbook.recipe_copy_between_backends.html.md#module-dol_cookbook.recipe_copy_between_backends) | Recipe: copy data between two backends that use different formats. |
| [`recipe_files_as_text`](_autosummary/dol_cookbook.recipe_files_as_text.html.md#module-dol_cookbook.recipe_files_as_text)                 | Recipe: a folder as a `{filename: text}` mapping.                  |
| [`recipe_filter_keys`](_autosummary/dol_cookbook.recipe_filter_keys.html.md#module-dol_cookbook.recipe_filter_keys)                     | Recipe: expose only some of a store's keys.                        |
| [`recipe_json_values`](_autosummary/dol_cookbook.recipe_json_values.html.md#module-dol_cookbook.recipe_json_values)                     | Recipe: store Python objects as JSON text.                         |
| [`recipe_translate_keys`](_autosummary/dol_cookbook.recipe_translate_keys.html.md#module-dol_cookbook.recipe_translate_keys)               | Recipe: show friendly keys over a backend with awkward ones.       |
| [`util`](_autosummary/dol_cookbook.util.html.md#module-dol_cookbook.util)                                                 | Utils for dol_cookbook.                                            |


# _autosummary/dol_cookbook.pipes.html.md

# dol_cookbook.pipes

A bunch of useful function compositions (Pipe instances)


# _autosummary/dol_cookbook.recipe_cached_keys.html.md

# dol_cookbook.recipe_cached_keys

Recipe: avoid re-listing a slow store.

Listing the keys of a remote store can be slow. `cached_keys` lists once and
remembers.

```pycon
>>> from dol import cached_keys
>>> class Slow(dict):
...     listings = 0
...     def __iter__(self):
...         Slow.listings += 1
...         return super().__iter__()
>>> store = cached_keys(Slow(a=1, b=2))
>>> list(store), list(store), list(store)
(['a', 'b'], ['a', 'b'], ['a', 'b'])
>>> Slow.listings
1
```


# _autosummary/dol_cookbook.recipe_copy_between_backends.html.md

# dol_cookbook.recipe_copy_between_backends

Recipe: copy data between two backends that use different formats.

A source backend holds pickles under `.pkl` keys; the target should receive
gzipped csv under `.csv.gz` keys. Both sides are wrapped so that, from the
outside, they look like the same `{name: rows}` mapping, and `update` copies.

```pycon
>>> import pickle
>>> from dol import ValueCodecs, KeyCodecs, Pipe
>>> src_backend = {
...     "file_1.pkl": pickle.dumps([["A", "B"], ["one", "two"]]),
...     "file_2.pkl": pickle.dumps([["apple", "pie"]]),
... }
>>> targ_backend = {}
>>> src = Pipe(KeyCodecs.suffixed(".pkl"), ValueCodecs.pickle())(src_backend)
>>> targ = Pipe(
...     KeyCodecs.suffixed(".csv.gz"),
...     ValueCodecs.csv() + ValueCodecs.str_to_bytes() + ValueCodecs.gzip(),
... )(targ_backend)
>>> targ.update(src)
>>> list(targ_backend)
['file_1.csv.gz', 'file_2.csv.gz']
>>> list(src) == list(targ)
True
>>> targ["file_1"] == src["file_1"]
True
```

Swap the dicts for `dol.Files(folder)` (or any other store) and nothing else changes.


# _autosummary/dol_cookbook.recipe_files_as_text.html.md

# dol_cookbook.recipe_files_as_text

Recipe: a folder as a `{filename: text}` mapping.

`Files` reads and writes bytes; `TextFiles` reads and writes text.

```pycon
>>> import tempfile
>>> from dol import Files, TextFiles
>>> folder = tempfile.mkdtemp()
>>> raw = Files(folder)
>>> raw["note.txt"] = b"hello"
>>> list(raw)
['note.txt']
>>> text = TextFiles(folder)
>>> text["note.txt"]
'hello'
>>> text["other.txt"] = "world"
>>> sorted(text)
['note.txt', 'other.txt']
>>> del text["other.txt"]
>>> list(text)
['note.txt']
```


# _autosummary/dol_cookbook.recipe_filter_keys.html.md

# dol_cookbook.recipe_filter_keys

Recipe: expose only some of a store’s keys.

`filt_iter` restricts which keys a store shows; the backend is untouched.

```pycon
>>> from dol import filt_iter
>>> backend = {"a.json": "{}", "b.txt": "hi", "c.json": "[]"}
>>> only_json = filt_iter(backend, filt=lambda k: k.endswith(".json"))
>>> list(only_json)
['a.json', 'c.json']
>>> "b.txt" in only_json
False
```

It also works as a decorator factory, to make a reusable filter:

```pycon
>>> json_only = filt_iter(filt=lambda k: k.endswith(".json"))
>>> sorted(json_only(backend))
['a.json', 'c.json']
```


# _autosummary/dol_cookbook.recipe_json_values.html.md

# dol_cookbook.recipe_json_values

Recipe: store Python objects as JSON text.

`ValueCodecs.json()` encodes values on write and decodes on read.

```pycon
>>> from dol import ValueCodecs
>>> backend = {}
>>> store = ValueCodecs.json()(backend)
>>> store["config"] = {"retries": 3, "tags": ["a", "b"]}
>>> backend["config"]
'{"retries": 3, "tags": ["a", "b"]}'
>>> store["config"]["tags"]
['a', 'b']
```

Codecs compose with `+`: add `str_to_bytes` to hold bytes instead of text.

```pycon
>>> bstore = (ValueCodecs.json() + ValueCodecs.str_to_bytes())({})
>>> bstore["x"] = [1, 2]
>>> list(bstore)
['x']
```


# _autosummary/dol_cookbook.recipe_translate_keys.html.md

# dol_cookbook.recipe_translate_keys

Recipe: show friendly keys over a backend with awkward ones.

`wrap_kvs` takes a `key_decoder` (backend key to outer key) and a
`key_encoder` (outer key to backend key); they must be inverses.

```pycon
>>> from dol import wrap_kvs
>>> backend = {"user_1.json": 1, "user_2.json": 2}
>>> users = wrap_kvs(
...     backend,
...     key_decoder=lambda k: k.removesuffix(".json"),
...     key_encoder=lambda k: k + ".json",
... )
>>> list(users)
['user_1', 'user_2']
>>> users["user_2"]
2
>>> users["user_3"] = 3
>>> sorted(backend)
['user_1.json', 'user_2.json', 'user_3.json']
```

For the common cases there are ready-made codecs: `KeyCodecs.suffixed('.json')`
does the same as the lambdas above.


# _autosummary/dol_cookbook.util.html.md

# dol_cookbook.util

Utils for dol_cookbook.


# about-this-build.html.md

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


