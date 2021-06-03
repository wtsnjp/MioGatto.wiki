### Getting started

Herein, `<paper id>` denotes the arXiv ID of the paper to annotate.

1. Start the server: `python -m server <paper id>`
2. Access to <http://localhost:4100/> with your browser.
3. Annotation with the Web interface.

![MioGatto screen shot](./img/page-top.png)

### Annotation procedure

1. Select a math identifier. The identifiers which have not yet annotated are shown with a gray background.
2. The annotation box will appear on the right side. Choose the most suitable candidate on the list.
3. Select a span of a source of grounding and click the "Add Source" button (if any)

### Some notes

* Strongly recommended managing your progress (in the `data/` directory) with VCS such as Git
* You may feel the dictionary (the mcdict list) is inappropriate, but please choose the best candidate on the list at this point
* Any suggestion about this annotation tool is welcome
