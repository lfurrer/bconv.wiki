# Formats

## Format-specific Options
Most input and output formats accept some options to control details of parsing and serialisation.
The options are given as keyword arguments to the top-level functions (`bconv.load`/`dump` etc.) or passed directly to the loader/formatter constructor.
The available options are described in the individual format documentation:

- [BioC](BioC)

For every format, there is a table of parameters, listing their name, type, default value and purpose.
If necessary, more details about each parameter is given in a *Notes* section.


## Format Properties
In addition, a short table with key-value pairs summarises some important properties of every format.
For all formats, this table states whether text and/or annotations can be represented.
This is vital information especially for choosing the right output format, in order to determine if all desired content can be exported.
The *stream type* property denotes how to open files (text or binary mode) whe providing a file-like object to `bconv.load`/`dump`.
For input documents, the *native type* and *lazy loading* properties are related to the `mode` parameter of `bconv.load`/`fetch`.
The first one defines whether `mode="native"` returns a `Document` or `Collection` object.
The second one reveals if `mode="lazy"` actually has a memory-saving effect.


## Loader and Exporter Classes
The loaders and exporters in `bconv` are classes with a shared interface.
They are exposed in the top-level dictionaries `bconv.LOADERS`, `bconv.FETCHERS` and `bconv.EXPORTERS`.

For example, the following call
```pycon
>>> doc = bconv.load(source, fmt=X, **options)
```
is equivalent to:
```pycon
>>> loader = bconv.LOADERS[X](**options)
>>> doc = loader.load_one(source)
```

For many use cases, the top-level functions `bconv.load[s]`, `bconv.fetch[s]` and `bconv.dump[s]` are more convenient.
In some contexts, a reusable loader or exporter can be more succinct, as it encapsulates the options:
```py
loader = bconv.LOADERS['bioc_xml'](byte_offsets=False)
for path in Path('train').glob('*.xml'):
	for doc in loader.iter_documents(path):
		# process the training documents
for path in Path('test').glob('*.xml'):
	coll = loader.collection(path, id_=path.stem)
	# process the test collections
```

### Loaders/Fetchers

All concrete loader types extend one of the three base classes `DocLoader`, `CollLoader` and `DocIterator`.
As a common interface, all loaders have a `load_one` method:

<pre>
DocLoader.<b>load_one</b>(<i>source, id_</i>)
</pre>
Load one file into a `Document` object.
<pre>
CollLoader.<b>load_one</b>(<i>source, id_</i>)
DocIterator.<b>load_one</b>(<i>source, id_</i>)
</pre>
Load one file into a `Collection` object.

Additionally, the following methods are available:
<pre>
DocLoader.<b>document</b>(<i>source, id_</i>)
</pre>
Load one file into a `Document` object.
<pre>
CollLoader.<b>collection</b>(<i>source, id_</i>)
</pre>
Load one file into a `Collection` object.
<pre>
CollLoader.<b>iter_documents</b>(<i>source, id_</i>)
DocIterator.<b>iter_documents</b>(<i>source, id_</i>)
</pre>
Iterate over `Document` objects.
Where possible, loading is performed lazily (see the _lazy loading_ format property).

In all methods, the parameter _`source`_ can be a path (i.e. a `str` or a path-like object) or a readable file-like object.
If it is an open file, its type (text or binary) must match the expectation of the respective format (cf. the _stream type_ format property).


### Exporters

All concrete exporter types extend `Formatter`.
There are three public methods:

<pre>
Formatter.<b>export</b>(<i>self, content, dest='.'</i>)
</pre>
Write the `Document` or `Collection` object _`content`_ to disk.
The destination _`dest`_ is specified as a path (type `str` or path-like).
If _`dest`_ points to an existing directory, a file name is constructed based on `content.id` or (if it is None/empty) `content.filename`.
Otherwise _`dest`_ is interpreted as the complete path.

<pre>
Formatter.<b>write</b>(<i>self, content, stream</i>)
Formatter.<b>dump</b>(<i>self, content, stream</i>)  # alias
</pre>
Write the `Document` or `Collection` object _`content`_ to a writable file-like object _`stream`_.
The stream type (text or binary) must match the expectation of the format (cf. the _stream type_ format property).

<pre>
Formatter.<b>dumps</b>(<i>self, content</i>)
</pre>
Serialise the `Document` or `Collection` object _`content`_ to a `str` or `bytes` object.
The type of the return value depends on the format (cf. the _stream type_ format property).

All formatters accept both `Document` and `Collection` objects.
However, not all formats are equally well suited to represent both levels.
For example, when serialising a collection to `txt` plain-text with `brat` stand-off annotations, the document boundaries are lost.
