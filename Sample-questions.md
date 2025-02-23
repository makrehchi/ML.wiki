1. 
A retail company wants to analyze customer purchasing behavior to improve product recommendations. They have collected a dataset containing customer transactions, including details such as age, gender, purchase history, and total spending.

The company wants to:

1. Predict whether a customer will buy a specific product based on their past purchase behavior.
2. Group customers into different segments based on their purchasing habits to offer targeted promotions.

Question:
Identify whether each task is an example of supervised or unsupervised learning.
Explain your reasoning.

Answer:

1. Predicting whether a customer will buy a specific product → Supervised Learning:
The task involves labeled data, where past customer purchases serve as historical training data to make predictions.
A model can be trained using examples of customers who did or did not buy the product, making it a classification problem.

2. Grouping customers into different segments based on purchasing habits → Unsupervised Learning:
This task does not have predefined labels.
The goal is to find hidden patterns in data and classify customers into groups without knowing their predefined categories, making it a clustering problem (e.g., using K-Means or Hierarchical Clustering).
---------------------------------------------------------------
2. 

Question 33: Metric vs. Non-Metric Functions  

Question Statement  
Consider the following distance function:  

$d_1(x, y) = |x - y|$   

- Determine whether  $d_1$  satisfy the four properties of a metric:  
  1. Non-negativity:  $d(x, y) \geq 0$   
  2. Identity of Indiscernibles:  $d(x, y) = 0$  if and only if  $x = y$   
  3. Symmetry:  $d(x, y) = d(y, x)$   
  4. Triangle Inequality:  $d(x, z) \leq d(x, y) + d(y, z)$   

- If one of them fails to be a metric, explain which property it violates and why.  

---

 Solution  

We will check each property for both  $d_1(x, y)$  and  $d_2(x, y)$ .

 Checking  $d_1(x, y) = |x - y|$   

1. Non-negativity:  
   - Absolute value is always non-negative:  
      $|x - y| \geq 0, \quad \forall x, y$  
   - ✅ Satisfies this property.

2. Identity of Indiscernibles:  
   - If  $x = y$ , then  $|x - y| = 0$ .  
   - If  $|x - y| = 0$ , then  $x = y$ .  
   - ✅ Satisfies this property.

3. Symmetry:  
   - By definition,  $|x - y| = |y - x|$ .  
   - ✅ Satisfies this property.

4. Triangle Inequality:  
   - The triangle inequality for absolute values states:  
      $|x - z| \leq |x - y| + |y - z|$
  
   - Since absolute value follows this rule,  
   - ✅ Satisfies this property.

🔹 Conclusion:  $d_1(x, y) = |x - y|$  is a valid metric function.  


 Final Answer:  
-  $d_1(x, y) = |x - y|$  is a valid metric.  

--------------------------------------------------------------------
3. 

Consider the following training dataset:

![image](https://github.com/user-attachments/assets/14246540-59d8-49e7-87de-9a6132ffe4d3)

If 𝑘=3 and a new data point (X1=3,X2=3) needs to be classified, Compute the Euclidean distance from the new point to each training example.
Determine the predicted class using majority voting.

----------------------------------------------------------------------
4.  Question 23: Perceptron Algorithm

 Question Statement
- Describe the Perceptron algorithm for binary classification.
- Suppose a perceptron model uses the decision function:

  $f(x) = \text{sign} (w_1 x_1 + w_2 x_2 + b)$

  Given:
  - $w_1 = 2$, $w_2 = -1$
  - Bias $b = 0.5$
  - Data point $(x_1 = 3, x_2 = 2)$

  Determine the predicted class for this point.

---

## Solution

 Step 1: Understanding the Perceptron Algorithm
The Perceptron Algorithm is used for binary classification and works as follows:

1. Initialize weights $w$ and bias $b$.
2. For each training example $(x_1, x_2)$:
   - Compute the weighted sum:

     $z = w_1 x_1 + w_2 x_2 + b$

   - Apply the sign activation function:

     $f(x) = \begin{cases} 
     +1, & \text{if } z \geq 0 \\
     -1, & \text{if } z < 0
     \end{cases}$
     

3. Update weights if the prediction is incorrect (not needed for this classification task).
4. Repeat until convergence or a stopping condition is met.

---

 Step 2: Compute the Perceptron Decision Function

We substitute the given values into the perceptron formula:


$z = (2 \times 3) + (-1 \times 2) + 0.5$



$z = (6) + (-2) + 0.5$



$z = 4.5$


---

 Step 3: Apply the Sign Activation Function
The perceptron activation function is:


$f(x) = \text{sign}(z)$


Since $z = 4.5$ is greater than 0, we classify the point as:


$f(x) = +1$


Thus, the predicted class for $(x_1 = 3, x_2 = 2)$ is +1.

---

 Final Answer:
- Predicted Class: $+1$  
- Reasoning: Since $z = 4.5$ is positive, the perceptron assigns it to the class +1.

---

 Additional Notes:
- If $z$ had been negative, the classification would be $-1$.
- The Perceptron Learning Rule updates weights as follows:

  
  $w_i = w_i + \alpha \cdot (y - \hat{y}) \cdot x_i$
  

  where $\alpha$ is the learning rate, $y$ is the true label, and $\hat{y}$ is the prediction.
---------------------------------
5. 
Consider a dataset with highly imbalanced classes (e.g., 95% Class A, 5% Class B).

(a) Suggest two techniques to address this issue.
Answer:

Resampling Methods: Oversampling the minority class or undersampling the majority class.

Using Alternative Metrics: Precision-Recall, F1-Score, AUC-ROC instead of Accuracy.

(b) Explain why Accuracy is not a good evaluation measure for imbalanced datasets.
Answer: Accuracy can be misleading when one class dominates. A model predicting only the majority class can achieve high accuracy but perform poorly on minority classes.

(c) What alternative evaluation metrics would you recommend, and why?
Answer: Precision, Recall, F1-Score, and AUC-ROC are better because they account for class imbalance.

Solution:

(a) Suggest two techniques to address this issue.
Answer:

Resampling Methods: Oversampling the minority class or undersampling the majority class.

Using Alternative Metrics: Precision-Recall, F1-Score, AUC-ROC instead of Accuracy.

(b) Explain why Accuracy is not a good evaluation measure for imbalanced datasets.
Answer: Accuracy can be misleading when one class dominates. A model predicting only the majority class can achieve high accuracy but perform poorly on minority classes.

(c) What alternative evaluation metrics would you recommend, and why?
Answer: Precision, Recall, F1-Score, and AUC-ROC are better because they account for class imbalance.

---------------------------------------
6. 
Suppose you are working with a dataset containing a categorical feature "City" with values {New York, Toronto, Paris, Tokyo}.
Explain two different encoding techniques to convert this feature into numerical form.
Which technique would you use if there is an inherent order between the categories?

Solution:

1. One-Hot Encoding (OHE)
One-Hot Encoding creates binary columns for each category.
If the dataset has N unique categories, OHE creates N binary features (0 or 1).
Example for the feature "City":

![image](https://github.com/user-attachments/assets/2e974231-8b54-4b04-915c-2a095fbaa3fd)

* Pros: Prevents models from assuming an ordinal relationship between categories.
* Cons: Creates high-dimensional data if there are many unique categories.

2. Label Encoding (Ordinal Encoding)
Label Encoding assigns a unique integer to each category:
![image](https://github.com/user-attachments/assets/9657a712-cd4a-44aa-9c3a-7e81aac6e9a8)

* Pros: Requires less memory, especially useful for high-cardinality features.
* Cons: Imposes an artificial order that may not exist (e.g., "Toronto" is not more than "New York").

If the categories have a natural order (e.g., "Low", "Medium", "High" for customer priority levels), Label Encoding is the best choice because it preserves ordinal relationships.
If the categories are nominal (no inherent order, like city names), One-Hot Encoding is preferred to avoid misleading the model.

Two Encoding Techniques:
* One-Hot Encoding (OHE): Converts categories into binary columns.
* Label Encoding: Assigns a unique integer to each category.
Which technique to use for ordered categories? Use Label Encoding when there is a natural ranking (e.g., education levels: Primary < Secondary < College < University).



