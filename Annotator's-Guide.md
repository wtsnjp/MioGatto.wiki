## Getting started

Herein, `<paper id>` denotes the arXiv ID of the paper to annotate.

1. Start the server: `python -m server <paper id>`
2. Access to <http://localhost:4100/> with your browser.
3. Annotation with the Web interface.

![MioGatto screen shot](./img-0.3.0/page-top.png)

The body of the document to annotate is shown in the left side. There are a sidebar at the right side, which provides you features to help you to perform the annotation. The plus sign (`+`) in each section can be clicked and the content will be expanded.

## Annotation procedure

You can annotate two type of information to each math identifier in documents with MioGatto:

* Mathematical concepts: the _meaning_ of an identifier
* Source of grounding: text spans in documents that are basis of the grounding

### Annotating mathematical concepts

#### 1. Select a math identifier

The identifiers which have not yet annotated are shown with a gray background. Just click arbitrary identifier you want to annotate. The information about the selected identifier and the candidate mathematical concepts (if any) will be shown in the "Concept" section.

![Selecting an identifier](./img-0.3.0/select-mi.gif)

#### 2. Add new concept to dictionary (if necessary)

If no mathematical concept is available, or there is no suitable concept for the occurrence, click the "New" button to add an entry to the dictionary. Fill the following information to the dialog that pop-ups:

* Description for the concept.
* Arity is the number of arguments for functions. If the concept is not a function, that concept is arity 0.
* Arguments type is the pattern of usage.

![Registering a new concept](./img-0.3.0/new-concept.gif)

#### 3. Choose the most suitable concept

On the candidate list of mathematical concepts, select one which you think the most suitable for the selected identifier occurrence. Click the corresponding radio button and click the "Choose" button.

![Selecting a concept](./img-0.3.0/choose-concept.gif)

### Annotating sources of grounding

#### 1. Annotate the concept for the occurrence first

Following the above instruction, please annotate the concept for the identifier occurrence first. Sources of grounding corresponding to the selected identifier can be only annotated after annotating a concept.

#### 2. Select a text span and add source of grounding

Make sure the intended identifier occurrence is selected. Select a text span that you think is a source of grounding. When a span is selected, "Add source" button will be shown. Click it to register the selected span as a source of grounding.

![Adding a source](./img-0.3.0/add-sog.gif)

To delete a source, just select the span of source you want to delete and click the "Delete source" button.

![Deleting a source](./img-0.3.0/delete-sog.gif)

## Some notes

* Strongly recommended managing your progress (in the `data/` directory) with VCS such as Git
* You may feel the dictionary (the mcdict list) is inappropriate, but please choose the best candidate on the list at this point
* Any suggestion about this annotation tool is welcome
