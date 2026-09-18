We would like to prove that, for a two discrete joint probability distributions $P \ll q$, both defined over $(X, \theta)$, we can decompose the [[Kullback-Leibler Divergence]] into two separate additive terms.

We remind ourselves that: 

$$
P(X,\theta) = P(X)P(\theta|X)
$$
and 

$$
q(X, \theta) = q(X)q(\theta | X)
$$


Now, let us take the ration of the right and left hand sides of both equalities: 

$$
\frac {P(X, \theta)}{q(X,\theta)} = \frac {P(X)}{q(X)} \frac{P(\theta|X)}{q(\theta |X)}
$$
Taking the logarithm of both sides and applying properties of logarithms: 

$$\log 
\frac {P(X, \theta)}{q(X,\theta)} = \log \frac {P(X)}{q(X)} + \log\frac{P(\theta | X)}{q(\theta | X)}
$$
Now, let's take the expectation of both sides with respect to $P(X,\theta)$, i.e. $\mathbb{E}_{P}[\cdot]$. using the fact that the expectation operator is linear: 


$$\mathbb{E}_{P}\left[\log 
\frac {P(X, \theta)}{q(X,\theta)}\right] = \underbrace{\mathbb{E}_{P}\left[\log \frac {P(X)}{q(X)}\right]}_{\text{marginal}} + \overbrace{\mathbb{E}_{P} \left[\log\frac{P(\theta|X)}{q(\theta | X)}\right]}^{\text{conditional}}
$$
The left hand side is, by definition: $D_\text{KL}(P \parallel q)$. Let us simplify both the marginal and conditional parts, starting with the conditional: 

$$
\mathbb{E}_{P} \left[\log\frac{P(\theta | X)}{q(\theta | X)}\right] = \sum_{x\in X}\sum_{k =0}^n P(x,\theta_k)\log \frac{P(\theta_k | x)}{q(\theta_k|x)}
$$
Using the fact that $P(x,\theta_k) = P(x)P(\theta_k |x)$:

$$
\sum_{x\in X}\sum_{k =0}^n P(x)P(\theta_k | x)\log \frac{P(\theta_k|x)}{q( \theta_k |x)}
$$
$P(x)$ does not depend on $k$, so we can bring it out the inner sum: 

$$
\sum_{x\in X} P(x)\sum_{k =0}^n P(\theta_k | x)\log \frac{P(\theta_k|x)}{q(\theta_k|x)}
$$
The inner sum corresponds to the definition of $D_{\text{KL}}(P(\theta|X) \parallel q(\theta | X))$, averaged over $X$: 

$$
\mathbb{E}_{P(X)}[D_{\text{KL}}(P(\theta|X) \parallel q(\theta | X))]
$$
Now onto the marginal: 

$$
\mathbb{E}_{P}\left[\log \frac {P(X)}{q(X)}\right]
$$
Expanding this: 

$$
\sum_{x\in X}\sum_{k=0}^nP(x,\theta_k)\log \frac{P(X)}{q(X)}
$$
Expanding $P(x,\theta_k)$: 

$$
\sum_{x\in X}\sum_{k=0}^n P(x)P(\theta_k|x)\log \frac{P(X)}{q(X)}
$$
We bring out all terms that are not a function of $k$ from the inner sum:


$$
\sum_{x\in X} P(x)\log \frac{P(x)}{q(x)}\sum_{k=0}^nP(\theta_k|x)
$$
For each $x \in X$, $\sum_{k=0}^{n}P(\theta_k|x) = 1$, so we are left with: 
$$
\sum_{x\in X} P(x)\log \frac{P(x)}{q(x)}
$$

which by definition is $D_{\text{KL}}(P(X)\parallel q(X))$. 

Combining both results, we get: 
$$
D_{\text{KL}}(P\parallel q) = D_{\text{KL}}(P(X)\parallel q(X)) + \mathbb{E}_{P(X)}[D_{\text{KL}}(P(\theta|X) \parallel q(\theta | X))]
$$
which proves the result. For continuous variables, sums are replaced with integrals, with a similar argument. For mixed random variables, the proof uses the [[Radon-Nikodym Derivative]], and the [[Chain rule for the Radon-Nikodym Derivative]].

