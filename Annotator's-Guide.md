## Getting started

Herein, `<paper id>` denotes the arXiv ID of the paper to annotate.

1. Start the server: `python -m server <paper id>`
2. Access to <http://localhost:4100/> with your browser.
3. Annotation with the Web interface.

![MioGatto screen shot](./img/page-top.png)

The body of the document to annotate is shown on the left side. There is a sidebar on the right side, which provides you with features to help you to perform the annotation. The plus sign (`+`) in each section can be clicked, and the content will be expanded.

## Annotation procedure

You can annotate two types of information to each math identifier in documents with MioGatto:

* Math concepts: the _meaning_ of an identifier
* Source of grounding: text spans in documents that are the basis of the grounding

### Annotating math concepts

#### 1. Select a math identifier occurrence

The identifier occurrences which have not yet been annotated are shown with a gray background. Just click the arbitrary identifier occurrence you want to annotate. The information about the selected identifier and the candidate math concepts (if any) will be shown in the "Concept" box.

![Selecting an identifier](./img/select-mi.gif)

#### 2. Add new concepts to the dictionary (if necessary)

If no math concept is available, or there is no suitable concept for the occurrence, click the "New" button to add an entry to the dictionary. Fill in the following information in the dialog that pop-ups:

* Description of the concept.
* Arity is the number of arguments for functions. If the concept is not a function, that concept is arity 0.
* Arguments type is the pattern of usage.

![Registering a new concept](./img/new-concept.gif)

You can edit the above information afterward by clicking the "edit" link at the end of each item in the "Concept" box.

#### 3. Assign a suitable math concept for an occurrence

On the candidate list of math concepts, select one which you think is the most suitable for the selected identifier occurrence. Click the corresponding radio button and click the "Assign" button.

![Selecting a concept](./img/assign-concept.gif)

#### Hint: Keyboard shortcuts

You can also select a math concept and assign it by using keyboard shortcuts. Use number keys (1-9) to select the corresponding math concept in the box, and press the Enter key to assign the selected concept.

After v1.1.0, `j` to "jump to next (unannotated) mi" and `k` to "jump to previous (unannotated) mi" are also supported.

### Annotating sources of grounding

#### 1. Annotate the concept for the occurrence first

Following the above instruction, please annotate the concept for the identifier occurrence first. Sources of grounding corresponding to the selected identifier can only be annotated after annotating a concept.

#### 2. Select a text span and add a source of grounding

Make sure the intended identifier occurrence is selected. Select a text span that you think is a source of grounding. When a span is selected, the "Add source" button will be shown. Click it to register the selected span as a source of grounding.

![Adding a source](./img/add-sog.gif)

To delete a source, select the span of the source you want to delete and click the "Delete source" button.

![Deleting a source](./img/delete-sog.gif)

#### Hint: Option to reduce highlighting

If you enable the "Highlight only relevant SoGs" option in the "Options" box in the sidebar, only sources that are associated with the same identifier type (the same surface) will be highlighted.

## Some notes

* Strongly recommended managing your progress (in the `data/` directory) with VCS such as Git.
* Any suggestion about this annotation tool is welcome. Please report to our [issue tracker](https://github.com/wtsnjp/MioGatto/issues).
