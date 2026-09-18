Imagine we are considering a coin toss, with $0$ being assigned to heads, and $1$ to tails. We would like to establish the Sample space of outcomes. For now, let's consider the space of a finite number of size $n$: 

$$
\Omega_x = \{0,1\}^n
$$

where each outcome is an $n$-tuple $\omega = (x_1, x_2, \dots, x_n) \in \Omega_n$.

which denotes the set of all possible sequences of $0$, $1$ valued strings. Let $X_i$ be the outcome of the $i-\text{th}$ coin flip, such that $X_i(\omega) = x_i$. The probability of any outcome $P(\omega)$, where $\omega \in \Omega_x$ is the joint probability: 

$$
P(\omega)=P(X_1=x_1, X_2 = x_2, \cdots, X_n = x_n)
$$
Let $\theta$ represent some parameter. 

$$
P(\omega | \theta)=P(X_1=x_1, X_2 = x_2, \cdots, X_n = x_n | \theta)
$$

If we denote $P(\theta)$ as our belief over the parameter, then the joint probability distribution is denoted by: 

$$
P(\theta, X_1, X_2, \cdots, X_n) = P(\theta)P(X_1, X_2, \cdots, X_n | \theta)
$$
The sample of space of a sequence of observations, is a sequence of random variables. 