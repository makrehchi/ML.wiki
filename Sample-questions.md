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


