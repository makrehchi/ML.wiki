# Question 1. 

A retail company wants to analyze customer purchasing behavior to improve product recommendations. They have collected a dataset containing customer transactions, including details such as age, gender, purchase history, and total spending.

The company wants to:

1. Predict whether a customer will buy a specific product based on their past purchase behavior.
2. Group customers into different segments based on their purchasing habits to offer targeted promotions.

Question:
Identify whether each task is an example of supervised or unsupervised learning.
Explain your reasoning.

### Answer

1. Predicting whether a customer will buy a specific product → Supervised Learning:
The task involves labeled data, where past customer purchases serve as historical training data to make predictions.
A model can be trained using examples of customers who did or did not buy the product, making it a classification problem.

2. Grouping customers into different segments based on purchasing habits → Unsupervised Learning:
This task does not have predefined labels.
The goal is to find hidden patterns in data and classify customers into groups without knowing their predefined categories, making it a clustering problem (e.g., using K-Means or Hierarchical Clustering).
---------------------------------------------------------------
# Question 2. 
 
Consider the following distance function:  

$d_1(x, y) = |x - y|$   

- Determine whether  $d_1$  satisfy the four properties of a metric:  
  1. Non-negativity:  $d(x, y) \geq 0$   
  2. Identity of Indiscernibles:  $d(x, y) = 0$  if and only if  $x = y$   
  3. Symmetry:  $d(x, y) = d(y, x)$   
  4. Triangle Inequality:  $d(x, z) \leq d(x, y) + d(y, z)$   

- If one of them fails to be a metric, explain which property it violates and why.  

### Solution  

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
# Question 3. 

Consider the following training dataset:

![image](https://github.com/user-attachments/assets/14246540-59d8-49e7-87de-9a6132ffe4d3)

If 𝑘=3 and a new data point (X1=3,X2=3) needs to be classified, Compute the Euclidean distance from the new point to each training example.
Determine the predicted class using majority voting.

----------------------------------------------------------------------
# Question 4. 


Suppose a perceptron model uses the decision function:

  $f(x) = \text{sign} (w_1 x_1 + w_2 x_2 + b)$

  Given:
  - $w_1 = 2$, $w_2 = -1$
  - Bias $b = 0.5$
  - Data point $(x_1 = 3, x_2 = 2)$

  Determine the predicted class for this point.


### Solution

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


 Step 2: Compute the Perceptron Decision Function

We substitute the given values into the perceptron formula:

$z = (2 \times 3) + (-1 \times 2) + 0.5$
$z = (6) + (-2) + 0.5$
$z = 4.5$


 Step 3: Apply the Sign Activation Function
The perceptron activation function is:


$f(x) = \text{sign}(z)$


Since $z = 4.5$ is greater than 0, we classify the point as:


$f(x) = +1$


Thus, the predicted class for $(x_1 = 3, x_2 = 2)$ is +1.

 Final Answer:
- Predicted Class: $+1$  
- Reasoning: Since $z = 4.5$ is positive, the perceptron assigns it to the class +1.

 Additional Notes:
- If $z$ had been negative, the classification would be $-1$.
- The Perceptron Learning Rule updates weights as follows:

  
  $w_i = w_i + \alpha \cdot (y - \hat{y}) \cdot x_i$
  

  where $\alpha$ is the learning rate, $y$ is the true label, and $\hat{y}$ is the prediction.
---------------------------------
# Question 5. 

Consider a dataset with highly imbalanced classes (e.g., 95% Class A, 5% Class B).

(a) Suggest two techniques to address this issue.
Answer:

Resampling Methods: Oversampling the minority class or undersampling the majority class.

Using Alternative Metrics: Precision-Recall, F1-Score, AUC-ROC instead of Accuracy.

(b) Explain why Accuracy is not a good evaluation measure for imbalanced datasets.
Answer: Accuracy can be misleading when one class dominates. A model predicting only the majority class can achieve high accuracy but perform poorly on minority classes.

(c) What alternative evaluation metrics would you recommend, and why?
Answer: Precision, Recall, F1-Score, and AUC-ROC are better because they account for class imbalance.

### Solution

(a) Suggest two techniques to address this issue.
Answer:

Resampling Methods: Oversampling the minority class or undersampling the majority class.

Using Alternative Metrics: Precision-Recall, F1-Score, AUC-ROC instead of Accuracy.

(b) Explain why Accuracy is not a good evaluation measure for imbalanced datasets.
Answer: Accuracy can be misleading when one class dominates. A model predicting only the majority class can achieve high accuracy but perform poorly on minority classes.

(c) What alternative evaluation metrics would you recommend, and why?
Answer: Precision, Recall, F1-Score, and AUC-ROC are better because they account for class imbalance.

---------------------------------------
# Question 6. 

Suppose you are working with a dataset containing a categorical feature "City" with values {New York, Toronto, Paris, Tokyo}.
Explain two different encoding techniques to convert this feature into numerical form.
Which technique would you use if there is an inherent order between the categories?

### Solution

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

--------------------------
# Question 7. 

A dataset has the following class distribution:  
- Positive (Yes): 8 instances  
- Negative (No): 4 instances  

A feature splits the dataset into two subsets:  
- Subset 1: 5 Yes, 1 No  
- Subset 2: 3 Yes, 3 No  

 Tasks:
1. Compute the entropy of the original dataset.  
2. Compute the entropy of each subset.  
3. Compute the weighted entropy after the split.  
4. Compute the information gain from this split.  

### Solution  

 Step 1: Compute the Entropy of the Original Dataset  
Entropy formula:  

$H(S) = - p_{\text{Yes}} \log_2 (p_{\text{Yes}}) - p_{\text{No}} \log_2 (p_{\text{No}})$

where:  
- $p_{\text{Yes}}$ = probability of "Yes" class  
- $p_{\text{No}}$ = probability of "No" class  

Given:  
- $p_{\text{Yes}} = \frac{8}{12} = 0.6667$  
- $p_{\text{No}} = \frac{4}{12} = 0.3333$  

Now, compute entropy:

$H(S) = - (0.6667 \log_2 0.6667) - (0.3333 \log_2 0.3333)$

Using logarithm values:  
- $\log_2 0.6667 \approx -0.5849$  
- $\log_2 0.3333 \approx -1.5850$  

$H(S) = - (0.6667 \times -0.5849) - (0.3333 \times -1.5850)$

$H(S) = (0.3899) + (0.5283) = 0.9182$

Thus, Entropy of the original dataset:  
$H(S) \approx 0.918$

Step 2: Compute the Entropy of Each Subset  

 Subset 1 (5 Yes, 1 No)  
- $p_{\text{Yes}} = \frac{5}{6} = 0.8333$  
- $p_{\text{No}} = \frac{1}{6} = 0.1667$  

$H(S_1) = - (0.8333 \log_2 0.8333) - (0.1667 \log_2 0.1667)$

Using logarithm values:  
- $\log_2 0.8333 \approx -0.2630$  
- $\log_2 0.1667 \approx -2.5850$  

$H(S_1) = - (0.8333 \times -0.2630) - (0.1667 \times -2.5850)$

$H(S_1) = (0.2192) + (0.4310) = 0.6502$

Thus, Entropy of Subset 1:  
$H(S_1) \approx 0.650


 Subset 2 (3 Yes, 3 No)  
- $p_{\text{Yes}} = \frac{3}{6} = 0.5$  
- $p_{\text{No}} = \frac{3}{6} = 0.5$  

$H(S_2) = - (0.5 \log_2 0.5) - (0.5 \log_2 0.5)$

Since $\log_2 0.5 = -1$,

$H(S_2) = - (0.5 \times -1) - (0.5 \times -1) = 0.5 + 0.5 = 1.000$

Thus, Entropy of Subset 2:  
$H(S_2) = 1.000$


 Step 3: Compute the Weighted Entropy After Split  

Weighted Entropy Formula:  

$H(S_{\text{split}}) = \frac{|S_1|}{|S|} H(S_1) + \frac{|S_2|}{|S|} H(S_2)$

- $|S_1| = 6$, $|S_2| = 6$, $|S| = 12$  
- $\frac{6}{12} = 0.5$  

$H(S_{\text{split}}) = (0.5 \times 0.650) + (0.5 \times 1.000)$

$H(S_{\text{split}}) = 0.325 + 0.500 = 0.825$

Thus, Weighted Entropy After Split:  
$H(S_{\text{split}}) = 0.825$


 Step 4: Compute Information Gain  

Information Gain Formula:  

$IG = H(S) - H(S_{\text{split}})$

$IG = 0.918 - 0.825$

$IG = 0.093$

Thus, Information Gain from the split:  
$IG \approx 0.093$

Final Answer
1. Entropy of original dataset: $0.918$  
2. Entropy of Subset 1: $0.650$  
3. Entropy of Subset 2: $1.000$  
4. Weighted entropy after split: $0.825$  
5. Information gain from the split: $0.093$  

 Conclusion
- The information gain is relatively low ($IG = 0.093$), indicating that the split does not reduce uncertainty significantly.
- A better feature may be needed for more effective classification.

----------------------
# Question 8. 
   
A company wants to classify emails as spam or not spam using the Naïve Bayes classifier. Given the following probabilities:

- $P(\text{Spam}) = 0.3$  
- $P(\text{Not Spam}) = 0.7$  
- $P(\text{Contains 'discount'} | \text{Spam}) = 0.8$  
- $P(\text{Contains 'discount'} | \text{Not Spam}) = 0.2$  

### Solution:

Using Bayes' theorem, calculate:

$P(\text{Spam} | \text{Contains 'discount'})$

 Step 1: Bayes’ Theorem Formula  
Bayes' Theorem states:

$P(A | B) = \frac{P(B | A) P(A)}{P(B)}$

where:
- $P(\text{Spam} | \text{Contains 'discount'})$ is the probability that an email is spam given that it contains the word "discount".
- $P(\text{Contains 'discount'} | \text{Spam})$ is the probability that a spam email contains "discount".
- $P(\text{Spam})$ is the prior probability of an email being spam.
- $P(\text{Contains 'discount'})$ is the total probability of an email containing "discount".

 Step 2: Compute $P(\text{Contains 'discount'})$  

Using the Law of Total Probability:

$P(\text{Contains 'discount'}) = P(\text{Contains 'discount'} | \text{Spam}) P(\text{Spam}) + P(\text{Contains 'discount'} | \text{Not Spam}) P(\text{Not Spam})$

Substituting values:

$P(\text{Contains 'discount'}) = (0.8 \times 0.3) + (0.2 \times 0.7)$

$= 0.24 + 0.14 = 0.38$


 Step 3: Compute $P(\text{Spam} | \text{Contains 'discount'})$  

$P(\text{Spam} | \text{Contains 'discount'}) = \frac{P(\text{Contains 'discount'} | \text{Spam}) P(\text{Spam})}{P(\text{Contains 'discount'})}$

$= \frac{(0.8 \times 0.3)}{0.38}$

$= \frac{0.24}{0.38}$

$= 0.6316$

Thus, $P(\text{Spam} | \text{Contains 'discount'}) \approx 0.632$.

 Step 4: Interpretation of the Result  
- Given that an email contains the word "discount", there is a 63.2% probability that it is spam.
- The probability of spam increased from 30% (prior probability) to 63.2%, showing that the word "discount" is a strong indicator of spam.
- However, to make more accurate predictions, we would need additional features (e.g., other words in the email, sender information, etc.).

 Final Answer
1. Total probability of an email containing "discount": $0.38$.  
2. Probability that an email is spam given it contains "discount": $0.632$ (63.2%).  
3. Interpretation: The presence of "discount" significantly increases the likelihood of an email being spam.

------------
# Question 9.

A model is used for fraud detection, and its performance is summarized in the confusion matrix below:
![image](https://github.com/user-attachments/assets/f5e8c58e-7591-41d0-b0d0-5cc231ca549e)

* Compute Accuracy.
* Compute Sensitivity (Recall) and Specificity.
* Why might Accuracy be misleading in this case? Suggest a better evaluation measure.
--------------------
# Question 9.  

A machine learning engineer is evaluating a model's performance using 5-fold cross-validation on a dataset containing 500 samples. The model's performance is assessed using accuracy, and the following accuracy scores are obtained for each fold:

- Fold 1: 85%  
- Fold 2: 82%  
- Fold 3: 88%  
- Fold 4: 84%  
- Fold 5: 86%  

 Tasks:
1. Explain the concept of k-fold cross-validation and its advantages.
2. Compute the mean accuracy and the standard deviation of the model’s performance across the 5 folds.
3. If a stratified k-fold approach were used instead of regular k-fold, what difference would it make?


### Solution

 Step 1: Explanation of k-Fold Cross-Validation
- Concept:  
  k-Fold Cross-Validation is a technique used to assess a model’s performance by dividing the dataset into k equal parts (folds). The model is trained on k-1 folds and tested on the remaining fold. This process is repeated k times, with each fold serving as the test set once. The final performance metric is the average score across all k iterations.
  
- Advantages:
  1. Reduces variance in performance estimates compared to a single train-test split.
  2. Ensures the model is tested on different subsets of the data.
  3. More reliable for small datasets since all data points contribute to training and validation.

 Step 2: Compute Mean Accuracy and Standard Deviation
The accuracy values from each fold are:

$A_1 = 85\%, \quad A_2 = 82\%, \quad A_3 = 88\%, \quad A_4 = 84\%, \quad A_5 = 86\%$

 (a) Mean Accuracy
The mean accuracy is given by:

$\mu = \frac{A_1 + A_2 + A_3 + A_4 + A_5}{5}$

$\mu = \frac{85 + 82 + 88 + 84 + 86}{5}$

$\mu = \frac{425}{5} = 85\%$

 (b) Standard Deviation
The standard deviation \( \sigma \) is given by:

$\sigma = \sqrt{\frac{1}{k} \sum_{i=1}^{k} (A_i - \mu)^2}$

$\sigma = \sqrt{\frac{(85-85)^2 + (82-85)^2 + (88-85)^2 + (84-85)^2 + (86-85)^2}{5}}$

$= \sqrt{\frac{0 + 9 + 9 + 1 + 1}{5}}$

$= \sqrt{\frac{20}{5}} = \sqrt{4} = 2$

Thus:
- Mean Accuracy: 85%
- Standard Deviation: 2%

 Step 3: Effect of Using Stratified k-Fold
- Regular k-Fold: The dataset is split randomly into k folds without considering class distribution.  
- Stratified k-Fold: Ensures each fold maintains the same class distribution as the original dataset.  
- Impact: Stratified k-Fold is useful for imbalanced datasets because it prevents scenarios where one fold may have more instances of a particular class, leading to biased evaluations.


 Final Answer
1. k-Fold Cross-Validation Concept & Benefits: Helps in model evaluation by dividing the dataset into k folds and reducing variance in performance estimation.  
2. Mean Accuracy: 85%  
3. Standard Deviation: 2%  
4. Effect of Stratified k-Fold: Maintains class distribution across folds, ensuring fairer model evaluation for imbalanced datasets.
-----------------
# Question 10

 Rewritten Question:  
You have implemented two classification models, Model A and Model B, on the same dataset. The models have the following performance characteristics:  

- Model A:  
  - Confidence Interval: 95%  
  - Average Accuracy: 80%  

- Model B:  
  - Confidence Interval: 85%  
  - Average Accuracy: 90%  

 Question:  
Which model would you prefer for deployment? Justify your answer by considering both accuracy and confidence factors.  

---

 Answer:  
The choice between Model A and Model B depends on the trade-off between accuracy and confidence in performance consistency.

 Comparing the Two Models:
- Model A has a higher confidence factor (95%), meaning it is more stable and less likely to vary significantly across different datasets or real-world scenarios. However, its accuracy (80%) is lower.
- Model B has a higher accuracy (90%), meaning it performs better on average. However, its confidence factor is lower (85%), suggesting that its performance might fluctuate more when applied to new data.

 Preferred Model:
- If consistency and reliability are the most important factors (e.g., medical diagnosis, fraud detection), Model A might be preferred because it provides a more stable performance even though its accuracy is lower.
- If maximizing predictive accuracy is the main goal (e.g., recommendation systems, marketing campaigns), Model B is preferable since it achieves higher accuracy.

 Final Decision:
If the application is high-risk (e.g., medical diagnosis, autonomous driving, security), Model A is safer due to its stability.  
If the goal is maximizing performance in a lower-risk domain (e.g., product recommendations, advertising, customer segmentation), Model B is the better choice.  
