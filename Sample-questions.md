1. A retail company wants to analyze customer purchasing behavior to improve product recommendations. They have collected a dataset containing customer transactions, including details such as age, gender, purchase history, and total spending.

The company wants to:

Predict whether a customer will buy a specific product based on their past purchase behavior.
Group customers into different segments based on their purchasing habits to offer targeted promotions.
Question:
Identify whether each task is an example of supervised or unsupervised learning.
Explain your reasoning.
---------------------------------------------------------------
2. 
### **Question 33: Metric vs. Non-Metric Functions**  

#### **Question Statement**  
Consider the following two distance functions:  

1. \( d_1(x, y) = |x - y| \)  
2. \( d_2(x, y) = \frac{(x - y)^2}{1 + |x - y|} \)  

- Determine whether **\( d_1 \) and \( d_2 \)** satisfy the **four properties of a metric**:  
  1. **Non-negativity**: \( d(x, y) \geq 0 \)  
  2. **Identity of Indiscernibles**: \( d(x, y) = 0 \) if and only if \( x = y \)  
  3. **Symmetry**: \( d(x, y) = d(y, x) \)  
  4. **Triangle Inequality**: \( d(x, z) \leq d(x, y) + d(y, z) \)  

- If one of them **fails** to be a metric, explain which property it violates and why.  

---

### **Solution**  

We will **check each property** for both \( d_1(x, y) \) and \( d_2(x, y) \).

#### **Checking \( d_1(x, y) = |x - y| \)**  

1. **Non-negativity:**  
   - Absolute value is always **non-negative**:  
     \[
     |x - y| \geq 0, \quad \forall x, y
     \]  
   - ✅ **Satisfies this property.**

2. **Identity of Indiscernibles:**  
   - If \( x = y \), then \( |x - y| = 0 \).  
   - If \( |x - y| = 0 \), then \( x = y \).  
   - ✅ **Satisfies this property.**

3. **Symmetry:**  
   - By definition, \( |x - y| = |y - x| \).  
   - ✅ **Satisfies this property.**

4. **Triangle Inequality:**  
   - The triangle inequality for absolute values states:  
     \[
     |x - z| \leq |x - y| + |y - z|
     \]  
   - Since absolute value follows this rule,  
   - ✅ **Satisfies this property.**

🔹 **Conclusion:** \( d_1(x, y) = |x - y| \) is a valid **metric function**.  

---

#### **Checking \( d_2(x, y) = \frac{(x - y)^2}{1 + |x - y|} \)**  

1. **Non-negativity:**  
   - Since squares are always non-negative,  
     \[
     (x - y)^2 \geq 0, \quad 1 + |x - y| > 0
     \]  
   - Therefore,  
     \[
     d_2(x, y) = \frac{(x - y)^2}{1 + |x - y|} \geq 0
     \]  
   - ✅ **Satisfies this property.**

2. **Identity of Indiscernibles:**  
   - If \( x = y \), then \( (x - y)^2 = 0 \), and thus  
     \[
     d_2(x, y) = \frac{0}{1 + 0} = 0
     \]  
   - However, if \( d_2(x, y) = 0 \), we must check whether it implies \( x = y \).  
   - Since the numerator \( (x - y)^2 = 0 \) only when \( x = y \),  
   - ✅ **Satisfies this property.**

3. **Symmetry:**  
   - Since \( (x - y)^2 = (y - x)^2 \),  
     \[
     d_2(x, y) = d_2(y, x)
     \]  
   - ✅ **Satisfies this property.**

4. **Triangle Inequality:**  
   - The triangle inequality states:  
     \[
     d_2(x, z) \leq d_2(x, y) + d_2(y, z)
     \]  
   - Consider small values of \( |x - y| \), where  
     \[
     d_2(x, y) \approx \frac{(x - y)^2}{1 + |x - y|}
     \]  
   - In certain cases, \( d_2(x, y) \) may violate the **triangle inequality** because the denominator introduces a **nonlinear scaling effect** that does not guarantee the additive property required for metrics.  
   - ❌ **Fails the triangle inequality.**

🔹 **Conclusion:** \( d_2(x, y) \) is **not** a valid metric because it **violates the triangle inequality**.  

---

### **Final Answer:**  
- **\( d_1(x, y) = |x - y| \) is a valid metric.**  
- **\( d_2(x, y) = \frac{(x - y)^2}{1 + |x - y|} \) is NOT a valid metric because it fails the triangle inequality.**  

---

Would you like additional examples or variations of this question? 🚀