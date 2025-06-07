# CSV Input

The ***CSV Input*** module reads a corpus of document from a CSV file.

# Specifications

The module `type` to use is `inputCSV`.

## Parameters

| Name     | Description                                                | Optional | Default                                |
|----------|------------------------------------------------------------|----------|----------------------------------------|
| `source` | Path to the input CSV file *                               | No       |                                        |
| `output` | Path to the output corpus JSON file **                     | No       |                                        |
| `fields` | Document attributes to read from the input `.csv` file *** | No       |                                        |
| `name`   | Corpus name                                                | Yes      | Name of the module in the YAML configs |

- \* This path is relative to the [source directory](MetaParameters_v2):
    - the CSV and GTR modules accept a `.csv` file;
    - the PDF module accept a directory input containing `.pdf` files;
    - the TXT module accepts either a single `.txt` file or a directory containing `.txt` files.
- \** This path is relative to the [data directory](MetaParameters_v2).
- \*** For example, if the input file has the columns `A,B,C`, and `fields` is set to `{"a":"A","c":"C"}`, then each document in the corpus file will have `"d":{"a":...,"c":...}` with the values from columns `A` and `C` respectively

## Example

Configuration:

```yaml
csvCorpusReader:
  type: inputCSV
  name: my_corpus
  source: dataset.csv
  output: corpus.json
  fileds:
    title: title
    date: year
    text: description
```

Output:
```json5
{
  "name": "my_corpus",
  "documents": [
    {
      "id": "1",
      "i": 1,
      "d": {
        "title": "title of first doc",
        "date": "2024",
        "text": "description of first doc"
      }
    },
    ...
  ]
}
```