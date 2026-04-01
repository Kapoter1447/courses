
---
# === Probability ===

## Combination




---
# === Random variables ===
## 1D rv
### Discrete
Discrete values only.

**Probability mass function (pmf):**
- The probability that the rv becomes a certain value. 
- All pmf:s add upp to one. 

**Cumulative distribution function (cdf):**
Probability that the rv takes a value less than or equal to a value. 
$$F(X) = P(X\le\space x)$$

### Continous
Can take any value in an interval.

**Probability density function (pdf):**
- The probability that a function will take a certain value, represented by area under the curve. 
- The area under the cruve is equal to one. 


**Cumulative distribution function (cdf):**
- Little guy looking back.

**Percentile**
The point (or x-value) which has b percent of the area to its left.
or when the cdf corresponds to a certain percent of the total area (i.e 1). 

---
## 2D r.v
### 2D discrete r.v
Joint pdf. All add up to one.

### 2D continous r.v
1. Draw the non-trivial domain. 
2. Draw the domain for the probability
3. Calculate double integral for the area from (2.)

**Marginal pdf:s**
- For $f_X$, integrate over y and vice versa.

### Independence of r.v:s
Two rv:s are independent if 
- Discrete: $p(x,y)=p_X(x)*p_Y(y)$. 
- Continous: $f(x,y)=f_X(x)*f_Y(y)$

==Unclear==

---
## Means, variances and covariances
### Means
= Expected value.
Denoted $\mu_X or E(X)$

**Discrete**
Example dice:
![[Pasted image 20260314174928.png]]

**Continous**
$$\int_{\infty}^{\infty}f*f(x)dx$$
==Unclear==
### Variances
= How spread out the values that X can take are. 
Denoted $\sigma^2_X\space or\space V(X)$.
Definerat:$$\sigma^2_X=V(X)=E(X- \mu x)^2 = E(X^2)-\mu^2_X=\sum x^2_ip(x_i)-(\sum x_ip(x_i))^2$$
### Covariances
// Verkar oviktigt
Measures the linear relation between two rv:s. 0 if not related.

### Random vectors
// Verkar oviktigt

---
## Special rv:s and CLT

### Exponential rv
When to use: 
Waiting time between two random happenings.

### Normal r.v
When to use: 
Collection of a large number of objects taking many different values around a value.
### Standard normal r.v
When to use: 
Finding cdf:s of normal rv:s. 

To do this you have to transform. ==Memorize==
Om$$X \sim N(\mu,\sigma^2)$$Då$$\frac{X-\mu}{\sigma}\sim N(0,1)$$
#### Central Limit Theorem - CLT
$$\frac{\bar{X} -\mu}{\sigma /\sqrt{n}} \sim N(0,1)  $$
Where:
- $\bar{X}$ is the measured mean
- $\mu$ is the theoretical mean
- $\sigma$ is the root of the variance ($\sigma^2$)
- $n$ is the number of random variables. 

### Binomial r.v
When to use: 
There are only two outcomes of a number of identical trials.

### Hypergeometric r.v
// Verkar oviktigt.
### Poission r.v
When to use: 
When a number of happenings in a fixed period (time/length/volume), generally appropriotate. 

---
# === Basics on statistics ===

There are ways to estimate mean, variance, proportion and median based on samples. But if there is an unknown parameter one has to do one of the following:
## Method of moments
A series of equations which can be added to calculation. Use as many equatiosn as there are unknown parameters.

==Memorize==
$$E(X)=\bar{x}$$
$$E(X^2)=\sum^n_{i=1} \frac{x^2_i}{n}$$
$$E(X^3)=\sum^n_{i=1} \frac{x^3_i}{n}$$
and so on...

**The difference between big and small X**
- X - Population mean
- $\bar{x}$ - Sample mean

---
## Maximum likelihood method
Use a given equation and put in the function. Take the logarithm LN and derivate and by magic you've now got an estimate.

==Memorize==
Discrete
$$L(\theta)=p(x_1)*p(x_2)*...*p(x_n)$$
Continuous
$$L(\theta)=f(x_1)*f(x_2)*...*f(x_n)$$

The derivate can be either zero (then the solutions is easy) or it is not. 
~~~~Gemini
- **Om derivatan är 0:** Lös ekvationen ln′L(θ)=0 för att hitta den punkt som maximerar funktionen. I denna kurs räknas det resulterande värdet alltid som ett maximum.
- **Om derivatan inte är 0:** Undersök likelihood-funktionens graf och dess definitionsmängd. Maximum hittas då ofta vid en gränspunkt, till exempel vid det största värdet i stickprovet (max{xi​}) om funktionen är strikt avtagande.
~~~~

---
# === Confidence Intervals ===
An interval where the a population parameter is likely in. Read formula paper for all of these. 
// Fyll på här efter hand
## One population mean
Cases:
1. Normal distribution, any n, known $\sigma^2$.
2. $n\ge30$
3. Normal distribution, any n, unknown $\sigma^2$ 

## Difference of two population mean
// Read formula paper.

---
# === Hypothesis tests ===
// Jag får inte in något i mitt huvud av att läsa det här just nu, kanske bättre att försöka tvinga mig igenom en uppgift istället. 

~~~~ Lecture12
Step one is to have a curve. In step2 we assume something, and observe the curve to get a value $TS$. In step 3 we see if it is reasonable or not. 
~~~~


**Powers**


**Type 2 errors**

---
# ===== Tentauppgifter och övrigt =====

**What criterias are there for a joint probability density function?**
The area under the curve should add up to one. 

**The mean for a 2D continuous variable**
Se formelblad.
$$E(g(x,y))=\int_{-\infty }^{\infty }\int_{-\infty }^{\infty }x\space y\space f(x,y)\space dxdy$$

**How to find conditional probability?**
~~~~
Generellt:
P(condition) är bara arean under kurvan. Så rita ut det på XY planet och ta inegralen under pdf:en. 

Om det är en condition med endast en variabel så räkna ut marginella funktionen (se formelbladet). Då är det en funktion för endast den variabeln. 
~~~~

// Not necessarily general solution
Only one condition:
1. Draw the function which is inputted in the conditionat probability $P(f(x,y))$
2. Use double integral to get the volume of the joint pdf over the drawn area. 

Two conditions:
$$P(A|B) = \frac{P(A \cap B)}{P(B)}$$









