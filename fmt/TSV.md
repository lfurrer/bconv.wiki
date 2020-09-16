# Tab-separated Values

Tab-separated values (TSV) is a straight-forward tabular format for annotations.
The data are organised into rows delimited by line breaks and fields sparated by tab characters.
For each annotated entity, there is a separate row with information about its position in the document (section type, character offset) and metadata (entity type, identifier etc.).

Besides the `tsv` format for annotations only, there is a `text_tsv` variant which includes the remaining text of the documents.
It features a row for every text token that is not part on an annotation, including positional information, but empty fields for the entity metadata.
In case of overlapping entities and sub-word annotations, (parts of) tokens will be repeated.
This is the main difference compared to the [CoNLL format](CoNLL), where the linearity of the input sequence is preserved, at the cost of annotations potentially being simplified.

The fields are as follows:
```
doc_id section sent_id entity_id start end term
```
Additional fields can be added by specifying keys for the entity metadata through the `fields` parameter.


## Examples

### `tsv` (entities only)

```
354896	Title	1	1	0	9	Lidocaine
354896	Title	1	2	18	34	cardiac asystole
354896	Abstract	2	3	90	99	lidocaine
354896	Abstract	2	4	142	152	depression
354896	Abstract	3	5	331	347	bradyarrhythmias
354896	Abstract	3	6	409	418	lidocaine
```

### `text_tsv` (all tokens)

```
354896	Title	1	1	0	9	Lidocaine
354896	Title	1		9	10	-
354896	Title	1		10	17	induced
354896	Title	1	2	18	34	cardiac asystole
354896	Title	1		34	35	.
354896	Abstract	2		36	47	Intravenous
354896	Abstract	2		48	62	administration
354896	Abstract	2		63	65	of
...
```

→ [Full example](https://github.com/lfurrer/bconv/blob/master/test/data/text_tsv/BC5CDR-example.tsv)


## Sources

A very short definition of the general TSV format is [given by the IANA][1].
The specific selection of fields used by `bconv` does not follow any standard.

[1]: https://www.iana.org/assignments/media-types/text/tab-separated-values


## Notes

- **Document structure:** Due to the document ID in the first field, the TSV format can be used for both single documents and multi-doc collections.
  The fields "section" (section type) and "sent_id" (sentence counter) provide information on document-internal structuring.
- **Metadata:** Only the document IDs and the section type (if available) are represented in the format.
- **Entity annotations:** By default, only positional information and an annotation ID are given.
  Through the `fields` parameter, additional entity information can be written to the output.
- **Whitespace:** If annotations span more than one word, the "term" field may contain whitespace.
  Since line breaks and tab characters are not allowed in the TSV format, they are replaced with spaces.
- **Offsets:** Character offsets are included in every row.
- **Discontinuous spans:** Currently, `bconv` does not support discontinuous annotations.


## Exporters

### `TSVFormatter`

#### Properties
| fmt                  | `tsv` |
| :------------------- | :---- |
| supports text        | no    |
| supports annotations | yes   |
| stream type          | text  |

#### Options
| name           | type          | default | purpose |
| -------------- | ------------- | ------- | ------- |
| fields         | Sequence[str] | `()`    | keys in `Entity.info` for the additional fields |
| include_header | bool          | `False` | add a header line

### `TextTSVFormatter`

#### Properties
| fmt                  | `text_tsv` |
| :------------------- | :--------- |
| supports text        | yes        |
| supports annotations | yes        |
| stream type          | text       |

#### Options
| name  | type            | default | purpose |
| ----- | --------------- | ------- | ------- |
| fields         | Sequence[str] | `()`    | keys in `Entity.info` for the additional fields |
| include_header | bool          | `False` | add a header line
