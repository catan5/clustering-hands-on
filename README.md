# clustering-hands-on

Part D: Reflection

What did you learn about the importance of hyperparameters and preprocessing in KNN?

I learned that hyperparameters—especially the number of neighbors (K) have a direct impact on how the KNN model behaves. A small K makes the model more sensitive to noise, while a larger K smooths the decision boundary but increases bias. As K increased, training accuracy decreased, showing how the model becomes less flexible and more generalized. Testing different K values helped identify the ideal balance between bias and variance.

Preprocessing also plays a major role because KNN relies on distance calculations. Scaling features ensures that no single variable dominates the distance metric. Overall, the exercise showed how both hyperparameter tuning and preprocessing steps directly influence model performance, and how these choices become even more important in more complex machine learning tasks.

How would you explain the strengths and weaknesses of KNN to a non-technical audience?

KNN is like walking onto a Chevrolet dealership lot and trying to figure out what kind of car a new model is. If you're unsure, you look at the cars parked closest to it usually similar models with small differences like color or trim. By comparing it to its “neighbors,” you can make a good guess about what it is.

Strengths:
KNN is simple, intuitive, and easy to understand. It adapts well when new data is added because it doesn't rely on a fixed formula it just looks at the closest examples.

Weaknesses:
KNN can be slow when making predictions because it has to compare a new item to many existing ones. It also struggles when there are too many features, especially if some of them do not matter. In those cases, the “neighbors” become harder to compare, and the model's accuracy can drop.
