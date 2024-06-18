### What is the 'Refine' Phase?

The platform evaluates the performance of a model across four key performance factors: 'All labels', 'Underperforming labels, 'Coverage', and 'Balance', and gives us an overall 'model rating'.

### Using 'Teach Entity' 

> When there is a performance warning, red dial, or performance indicator next to an entity.

> When the F1 score on a given entity is low.

> When there may not always be obvious context within the text for an entity, or there is lots of variation within the entity values for a given type.

### Using 'Check Entity' 

> 'Check entity' is often recommended by the platform when there is low recall, but high precision. This is when the predictions the platform makes are very accurate, but a lot of the time where the entity has been applied, it doesn’t catch these examples.

> Identify inconsistencies in the reviewed set.

> Improve the model's understanding of the entity, by ensuring that the model has correct and consistent examples to make predictions.

> This will improve the recall of an entity.


### Using 'Missed Entity' 

> 'Missed entity' is often recommended by the platform when there is high recall, but low precision. This is when we’re incorrectly predicting entities a lot, but when we do predict them correctly - we catch many of the examples that should be there. 

> Identify examples in the reviewed set that should have the selected entity but do not.

> Identify partially labelled verbatims which can be detrimental to the model's ability to predict an entity.

> This will improve the precision of an entity.

> Ensure the model has correct and consistent examples to make predictions from.

### When to stop training your entities

> When to stop training your entities
*  There should not be performance warnings on any of your entities.
*  An amber performance indicator tells us when an entity’s performance is less than satisfactory.
*  A red performance indicator tells us when an entity is performing poorly.
*  A red entity performance dial tells us that not enough examples have been provided. 



> Entity precision and recall is appropriate for your use

> F1 score is ideally greater than 90%








