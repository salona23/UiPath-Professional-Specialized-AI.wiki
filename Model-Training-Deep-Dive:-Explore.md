## Introduction to the 'Explore' Phase

'Explore' is the core phase of model training. It is where you provide the bulk of the training examples that your model needs and is therefore where you will spend the majority of the overall training time.

### What to consider whilst labeling in 'Explore'

* Only a few examples can lead to predictions ( as little as two or three example) 

* At least twenty five examples per label are needed for validation

* No more than 10-12 examples when using 'search' functionality

***

### Training using 'Shuffle'

> ‘Shuffle’ presents a completely random selection of verbatims and is the most unbiased training mode. You should review at least 10% of your total reviewed data using 'Shuffle'.

### Training using 'Teach'

> ‘Teach Label’ presents verbatims for which the model is most unsure whether the selected label/entity applies or not. 'Teach Label' is the most important label-specific training mode.
> It will show you unreviewed verbatims?

### Training using 'Low Confidence'

> * ‘Low Confidence’ presents verbatims that don't have any confident informative predictions, and the model is unsure of how to label them. It’s one of the most effective ways to improve the model’s coverage.

> * It's recommended to review at least four full pages in this training mode.

### What if there aren't enough examples for 'Teach' to work effectively?

> * Using entity filters: you can filter by predicted entities in the filter bar.
> * Search for terms which would surface text containing entities of this kind








