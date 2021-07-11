The annotation data for each document made by MioGatto is stored in two JSON files: the Math concept dictionary (`<ID>_mcdict.json`) and annotation data (`<ID>_anno.json`).

# Math concept dictionary (v0.2)

This stores the user-created dictionary data for each document. Its top-levels keys are:

- `annotator` (string): The name of the annotator who creates the dictionary.
- `mcdict_version` (string): The version of mcdict specification. Currently `0.2`.
- `concepts` (object): The dictionary of math concepts itself

In the `concepts` objects, math concepts are stored for each identifier type. Data for an identifier type is stored in the key of its Unicode hex code point.

```json
    "concepts": {
        "44": {
            "identifiers": {
                "default": [
                    {
                        "args_type": [],
                        "arity": 0,
                        "description": "Sample concept 1"
                    }
                ],
                "roman": [
                    {
                        "args_type": [],
                        "arity": 0,
                        "description": "Sample concept 2"
                    }
                ]
            },
            "surface": {
                "text": "D",
                "unicode_name": "LATIN CAPITAL LETTER D"
            }
        }
    }
```

# The annotation data (v0.2)

The top-level keys for this are:

- `annotator` (string): The name of the annotator who creates the dictionary.
- `anno_version` (string): The version of the annotation data specification. Currently `0.2`.
- `mi_anno` (object): The actual annotation data

Annotation data just stores the ID of the annotated math concept and the IDs of start and end of word `<span>` tags for sources of grounding. Each occurrence is represented in the ID of the `<mi>` tag. The `concept_id` is the position of the concept in the corresponding entry of the dictionary.

```
    "mi_anno": {
        "S1.E1.m1.1.1": {
            "concept_id": 0,
            "sog": []
        },
    }
```