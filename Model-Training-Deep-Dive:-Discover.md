## Key things to consider while labeling in the 'Discover' phase:

* 'Empty' clusters
* Important text is highlighted
* You can and should assign multiple relevant labels to verbatims
* Label carefully and consistently
* Some clusters may not be relevant to you


***
### `What is the 'Discover' Phase?`

* Discover’ is the first phase of model training, as well as a key platform feature.
* ‘Clusters’ group together verbatims that the platform believes share similar themes, concepts, or intents. In this training mode, you can bulk-label verbatims to quickly build up some initial training data.
* Search' can also be used sparingly to seed initial examples for labels that have not appeared frequently in the clusters.


***

### `Understanding Label and Entity Predictions`

* Predictions are where the platform, based on its understanding of the data and training completed, computes that a concept (i.e. label) or data point (i.e. entity) exists within a communication, with a confidence score between 0 and 100%.

* Label suggestions are only a heuristic tool to make it quicker to apply relevant labels whilst training.

* When you start accepting label predictions on a verbatim, other predictions remain as suggestions so you can easily add them as well.

* For entities, you need to ensure that both the entity type and value are correct before confirming a prediction.

* In many training modes, label suggestions persist to make it easy to train a selected label, or catch missed predictions from earlier training.

* Ignoring label suggestions is completely fine - they have no impact to analytics or downstream label predictions.



***


## How to Train Using ‘Clusters'

**You can also change the number of verbatims you see on a given page by adjusting the ‘verbatims per page’ on the righthand side of the page, as well as navigating to different pages within a given cluster.**

### Best practice for labeling clusters

**Review at least the first page of each cluster**

* > The platform generates 30 clusters at a time -- when first training we recommend reviewing the first page of each cluster
* > We recommend sticking with the default setting of 6 verbatims per page


### Process of labeling clusters

* > You can assign both labels and entities to when labelling clusters.

* > There are thirty clusters of twelve verbatims. It’s important to work your way through each of them (but skipping ones that are not relevant), as this is a great way to provide initial training examples for the platform to learn and make predictions from.

* > The clusters will re-train after a significant amount of labelling has been done, and generate new clusters that try to find new themes.


***


## `How to train using ‘Search’`

The 'Search' functionality in 'Discover' is used to search for key terms and phrases within the text of the verbatims. 

> **Note: If you want to return only exact matches, you can add quotation marks (" ") around your search term.**


> **If you want to seed some of your existing labels with examples via search (used sparingly), you can do it via the Discover or Explore page, or by turning off guidance in Train before selecting the Discover phase and then search.**








