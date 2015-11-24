At its inception, RERUM accepted SharedCanvas Manifest and Canvas documents as primary organizing principles for the objects being studied (usually manuscripts in this case). These containers, in a broad sense, organize actual content for display as in publication or exhibition. In some cases, such as a report or a monograph, the object itself gains a holistic meaning through its organization of the content, while others, such as indices or aggregations have little holistic meaning, but lend each item within it whatever authority it may gain by being listed. Importantly, the container is a semantic one that makes suggestions as to how it ought to be consumed for itself - the resources referenced within it are unchanged by it and the annotations made against it are discrete.

## Manifest and Canvas
[IIIF](http://iiif.io) does a great job explaining the SharedCanvas model and imagining it in the first place. Each Canvas is the placeholder for one or more facsimile image of a manuscript. While this model has been extended to other images for annotation, most of its use cases are codices or scrolls of some sort. The Manifest, then, is nothing more than a described aggregation object which stands in for the manuscript or other image collection.

Display for these objects includes the images exploration (and sometimes choice) in sequence, the annotations which may select parts of a Canvas for a variety of reasons, and the metadata or other descriptive information about services, delivery, provenance, structure, authorship, etc. Viewers like Mirador realize this model in an interface that exhibits each resource aggregation competently, providing access to all these pieces.

## Essay
An `Essay` is constructed by a researcher to make extended statements, provide evidence, and assert connections among many resources. Like a Manifest, an `Essay` holds a set of resources in a sequence, but unlike a Manifest, the order may not be as flat. The resources referenced may be of any type, but are conventionally text, media, applets, figures, and charts. Each of these may have special display cases, but the basic structure will be as follows:

* **Text** resources are character strings of generally simply encoded content. The display for web or print for these is completely described in structural annotation or transformation rules.
* **Media** includes images, video, audio, or any emerging non-text node (such as canvas, for example) which inserts itself simply into the flow of the document. Layout will be controlled with simple style rules guiding size and wrapping.
* **Applets** are any block of code that is inserted into the flow as a specialized type of media. Some applets may require specially handling for launching, focus, etc., making them more complicated than most media elements. In this category, there is also a greater danger of poor accessibility or limitations on interactions or compatibility.
* **Figures** enhance images in the same way Canvases do. A figure carries with it a simple exposure of an image resource with accompanying metadata and annotations.
* **Charts** encompasses all visualizations of data. The resource data will be transformed simply by characterizing it as a class of chart, which can be displayed in the flow of the document.

Once these resources are ordered appropriately, the `Essay` is connected to other resources by means of an annotation list. Each annotation on the list can be described to suggest display within the context of the `Essay` itself.

* **Footnotes** intend an inline reference with some visual indicator that the segment identified has an available annotation. A dynamic webpage offers some variety in how this is visualized, but it should always be at least partly visible in its hidden state and easily visible (pop-up, modal, sidebar) on request. In a print style layout, the expectation is that the resource is dereferenced at least one step immediately following the parent section of the annotated resource.
* **Endnotes** are more traditional  

## Chart

## Figures
