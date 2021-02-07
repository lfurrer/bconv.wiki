# `bconv` Documentation

`bconv` has an API modeled after that of Python's `pickle` and `json` libraries.
In particular, there is a pair of top-level functions `load`/`dump` which convert between a format-specific serialisation and a Python representation in memory.

```pycon
>>> import bconv
>>> with open('path/to/example.json', encoding='utf8') as f:
...     coll = bconv.load(f, fmt='bioc_json')
>>> coll
<Collection with 37 subelements at 0x7f1966e4b3c8>
>>> with open('path/to/example.conll', 'w', encoding='utf8') as f:
...     bconv.dump(coll, f, fmt='conll', tagset='IOBES', include_offsets=True)
```

Unlike `json` or `pickle`, `bconv` is not a parser/serialiser for a single format, but for a [whole range of different formats](Formats).
The loaded contents aren't arbitrary Python types, but instances of a [specific document model](Doc-Model) appropriate for representing annotated text.
From this internal representation, the contents can be exported into any of the supported formats.


## Loader Functions `load`, `loads`, `fetch`

The functions `bconv.load`, `bconv.loads` and `bconv.fetch` allow loading a document or collection of documents from a specific format into a Python representation.

```py
bconv.load(
    source: str|Path|IO,
    fmt: str = None,
    mode: str = 'native',
    id: int|str = None,
    **options) -> bconv.Collection|bconv.Document
```
> Load a document or collection from a file.
> - _`source`_ may be a path or a readable file-like object.
>   If it is an open file, its type (text or binary) must match the expectation of the respective format (cf. the _stream type_ [format property](Formats#format-properties)).
> - _`fmt`_ specifies the format to use.
>   It must be one of the format names listed [here](Formats#format-specific-options) or in `bconv.LOADERS`.
>   This parameter is semi-optional: if _`source`_ is a path and the file extension is the same as the format name (eg. _path/to/file.conll), _`fmt`_ may be omitted.
> - _`mode`_ determines the return type:
>   - `"native"`: a `Document` or `Collection` object, depending on the format (cf. the _native type_ [format property](Formats#format-properties));
>   - `"collection"`: a `Collection` object wrapping all content;
>   - `"lazy"`: an iterator of `Document` objects, consumed lazily if possible.
> - _`id`_ can be an arbitrary identifier for the loaded document or collection.
>   It will be accessible as an attribute `id` on the returned object.
>   It is not particularly important to set this parameter (and it can even be automatically inferred from the content for some formats), but may be convenient in some cases.
> - Any [format-specific _`options`_](Formats) can be passed as keyword arguments.

```py
bconv.loads(
    source: str|bytes,
    fmt: str,
    mode: str = 'native',
    id: int|str = None,
    **options) -> bconv.Collection|bconv.Document
```
> Load a document or collection from a `str` or `bytes` object.
>
> This is a mere convenience function that internally wraps _`source`_ in an `io.StringIO` or `io.BytesIO` object and passes it to `bconv.load`.
> The type of _`source`_ (`str`/`bytes`) must match the expectation of the respective format (cf. the _stream type_ [format property](Formats#format-properties)).
> The _`fmt`_ parameter is not optional, as there is no obvious way to reliably guess the file format without a file name.

```py
bconv.fetch(
    query: str|Sequence[str],
    fmt: str,
    mode: str = 'native',
    id: int|str = None,
    **options) -> bconv.Collection
```
> Load a collection from a remote service.
>
> Currently, PubMed abstracts and PMC articles can be fetched from [NCBI's efetch service][1].
> **Note:** Even though it is not technically enforced, requests to NCBI [should include the caller's e-mail address][2] (specify it as a keyword parameter `email`).
> - _`query`_ specifies the documents to retrieve.
>   It is a sequence or comma-separated list of PubMed or PMC IDs.
>   Note that non-existing IDs are silently skipped; `bconv` does not attempt to check the returned collection for completeness.
> - _`fmt`_ may be `"pubmed"` or `"pmc"`.

[1]: https://www.ncbi.nlm.nih.gov/books/NBK25499/#chapter4.EFetch
[2]: https://www.ncbi.nlm.nih.gov/books/NBK25499/#_chapter4_General_Usage_Guidelines_


## Exporter Functions `dump`, `dumps`

The functions `bconv.dump` and `bconv.dumps` serialise a loaded document or collection to disk or memory.

```py
bconv.dump(
    content: bconv.Collection|bconv.Document,
    dest: str|Path|IO,
    fmt: str = None,
    **options)
```
> Serialise a document or collection to disk.
> - _`content`_ is a `Document` or `Collection` object to be serialised (see the note below for limitations to the choice of the type).
> - _`dest`_ is the destination for writing the data, given as a path or a writable open file.
>   If it is an open file, its type (text or binary) must match the expectation of the respective format (cf. the _stream type_ [format property](Formats#format-properties)).
>   If _`dest`_ is a path to an existing directory, a file name is constructed based on `content.id` or (if it is `None`/empty) `content.filename`.
> - _`fmt`_ specifies the format to use.
>   It must be one of the format names listed [here](Formats#format-specific-options) or in `bconv.EXPORTERS`.
>   This parameter is semi-optional: if _`dest`_ is a path and the file extension is the same as the format name (eg. _path/to/file.bionlp_), _`fmt`_ may be omitted.
> - Any [format-specific _`options`_](Formats) can be passed as keyword arguments.

```py
bconv.dumps(
    content: bconv.Collection|bconv.Document,
    fmt: str,
    **options) -> str|bytes
```
> Return the serialisation of a document or collection as a `str` or `bytes` object.
>
> The parameters are the same as for `bconv.dump`.
> The _`fmt`_ parameter is not optional though, as there is no way to guess.
> The type of the return value depends on the format (cf. the _stream type_ [format property](Formats#format-properties)).

**Note:** `bconv.dump` and `bconv.dumps` accept both `Document` and `Collection` objects.
However, not all formats are equally well suited to represent both levels.
For example, when serialising a collection to `txt` plain-text with `brat` stand-off annotations, the document boundaries are lost.


## Loader and Exporter Classes

`bconv`'s functions `load`, `loads`, `fetch`, `dump` and `dumps` are high-level wrappers around a hierarchy of [loader and exporter classes](Loaders-and-Exporters), which can also be instantiated directly.
