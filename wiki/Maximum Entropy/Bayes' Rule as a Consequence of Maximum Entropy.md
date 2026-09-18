The derivation via the [[Chain rule for Relative Entropy]], and the [[Marginal Relative Entropy Lemma]] is the most straightforward one, that does not require an extra Lagrange multiplier assumption, and simplifies it a lot. 


## Problem Statement

Imagine we have $q(\theta, X)$ as our prior belief over the space of observables and parameters. Now, we have an observation such that, over any candidate posterior $P$, we require its marginal over $X$

$$
P(X = x_1) = 1
$$
Now, in order to find the posterior, we minimize the [[Kullback-Leibler Divergence]] over all possible candidate posteriors that satisfy the constraint set $\mathcal{C}$:

$$
\underset{P\in \mathcal{C}}{\operatorname{arg\,min}} \ D_{\text{KL}}(P\parallel q)
\tag{1}
$$

Where the constraint set would be defined as: 

$$
\mathcal{C} = \{P(X,\theta) | P(X = x_1) \}
$$

We would consider the posterior as the candidate $P$ distribution that minimizes the above objective.

Proof. Let us expand $P(X,\theta)$, using the [[Chain rule of Probability]]:

$$
P(X, \theta) = P(X)P(\theta|X)
$$
It is important to realize that this equality does not concern in any way, the relationship between the posterior $P$ and the prior $q$, but rather the relationship between the marginal, conditional and the joint distributions, over the random variables of interest. Hence it is important to distinguish between Bayes' rule, and [[Bayes' Identity]], a.k.a Bayes' theorem.

Now, in order to for the constraint to take effect, meaning in order to have $P \in \mathcal{C}$ we realize that: 

$$
P(X=x_1) = 1 \iff P(X) = \delta_{x_1}(X)
$$
In the discrete case, which we are arguing for here, the delta represents the [[Kronecker Delta Function]] of $X$ and $x_1$. 


According to the [[Chain rule for Relative Entropy]], we can decompose the above objective, from the joint form into: 


$$
D_{\text{KL}}(P\parallel q) = D_{\text{KL}}(P(X)\parallel q(X)) + \mathbb{E}_{P(X)}[D_{\text{KL}}(P(\theta|X) \parallel q(\theta | X))]
$$

Now, in order to apply the constraint, we see that the constraint suggests: $P(X) = \delta_{x_1}(X)$, which we can apply directly to both terms on the right hand side. Applying it to the first term: 

$$
D_{\text{KL}}(P(X)\parallel q(X)) = D(\delta_x(X) \parallel q(X)) = \sum_{x\in \mathcal{X}} \delta_{x_1}(x) \log \frac{\delta_{x_1}(x)}{q(x)}
$$
The above sum is of the form $0 \log 0 = 0$, in all $x \ne x_1$. For $x = x_1$, we have: 

$$
\delta_{x_1}(x_1)\log\frac{\delta_{x_1}(x_1)}{q(x_1)} = 1\times \log\frac{1}{q(x_1)} = -\log q(x_1)
$$

This is a constant that is not in terms of the candidate posterior $P$, and hence it will not affect the optimization and the objective.

Let's look at the second term: 

$$
\mathbb{E}_{P(X)}[D_{\text{KL}}(P(\theta|X) \parallel q(\theta | X))] = \sum_{x \in \mathcal{X}} P(x) D_{\text{KL}}(P(\theta | x)\parallel q(\theta | x))
$$
substituting $P(X) = \delta_{x_1}(X)$: 


$$
\sum_{x \in \mathcal{X}} \delta_{x_1}(x) D_{\text{KL}}(P(\theta | x)\parallel q(\theta | x))
$$
For all $x \ne x_1$, since $D_{\text{KL}}(\cdot \parallel \cdot)\ge0$, the summand is $0$. For $x = x_1$, we get: 


$$
1 \times D_{\text{KL}}(P(\theta | x_1)\parallel q(\theta | x_1)) = D_{\text{KL}}(P(\theta | x_1)\parallel q(\theta | x_1))
$$
So now the above objective becomes: 

$$
\underset{P\in \mathcal{C}}{\operatorname{arg\,min}} \ D_{\text{KL}}(P(\theta | x_1)\parallel q(\theta | x_1))
\tag{2}
$$
As mentioned before this term is always non-negative. The objective will attain its minimum at $0$. Based on the properties of the [[Kullback-Leibler Divergence]], This will happen only when: 


$$
P(\theta | x_1) = q(\theta | x_1)
$$
We now use the [[Chain rule of Probability]], to get:

$$
P(X, \theta) = P(X)P(\theta|X) = \delta_{x_1}(X)q(\theta|x_1)
$$

This posterior is indeed a candidate posterior (it satisfies the constraint), and unique. Hence we have now found the new posterior $P$ that attains minimum KL-Divergence, in closed form. 


To obtain the posterior over the parameter $\theta$, we can marginalize over $X$: 


$$
P(\theta) = \sum_{x \in \mathcal{X}} P(X,\theta) = \sum_{x \in \mathcal{X}} \delta_{x_1}(x)q(\theta|x_1) = q(\theta|x_1)
$$
Succinctly: 

$$
\boxed{P(\theta) = q(\theta|x_1)}
$$
This argument can be extended to continuous case, by considering conditioning as a limit of $\epsilon$-balls, as $\epsilon \rightarrow 0$. The general measure theoretic case requires an analysis using the [[Disintegration Theorem]].

The above argument also readily extends to the case where we are looking at the joint distribution of a sequence of observables: $(\theta, X_1, X_2, \cdots, X_n)$, with little modification. In addition, in order to obtain [[Jeffery's Update Rule via Maximum Entropy]], a very similar argument is given, where the evidence is instead a soft uncertain distribution over the marginal $P(X)$.