The Fisher information is a specific quantity defined for subclass of distributions, parametric distributions. Let $P_{\theta}(X)$ or $P(X|\theta)$  represent such a distribution, that is defined via a parameter. Let's say we perturb the parameters of $P_{\theta}$, by a $\Delta\theta$ vector, resulting in $P_{\theta + \Delta\theta}$. How much will we be surprised, or how different will the new distribution be, compared to the old one?

Let's measure this via the [[Kullback-Leibler Divergence|KL Divergence]]: 

$$
D_{KL}(P_{\theta + \Delta\theta}||P_{\theta}) = \sum_{x\in \mathcal{X}}P_{\theta+\Delta\theta}(x)\log \frac{P_{\theta+\Delta\theta}(x)}{P_{\theta}(x)}
$$

, we can write the Taylor series expansion in terms of $\Delta\theta$:

Let us denote $f_{\theta}(\Delta\theta) = D_{KL}(P_{\theta + \Delta\theta}||P_{\theta})$, and let us write the Taylor series expansion of $f_{\theta}(\Delta\theta)$, we can do this since the above expression is twice differentiable around $\Delta\theta = 0$: 

$$
f_{\theta}(\Delta\theta)=f_{\theta}(0) + \nabla_{\Delta \theta} \ f_\theta(\Delta\theta)|_{\Delta\theta = 0}^T\Delta\theta + \frac{1}{2}\Delta\theta^T\nabla^2_{\Delta\theta}f_{\theta}(0)\Delta\theta + \mathcal{O}(||\Delta\theta||^3)
$$
Let us evaluate the terms above, one by one, starting with $f_{\theta}(0)$. If the perturbation is zero, we get 

$$
f_{\theta}(0) = D_{KL}(P_{\theta + 0}||P_{\theta}) = f_{\theta}(\Delta\theta) = D_{KL}(P_{\theta}||P_{\theta}) = 0
$$
since the KL divergence of a distribution with itself is 0.


Let us evaluate the second term, which means evaluating $\nabla_{\Delta \theta} \ f_\theta(\Delta\theta)|_{\Delta\theta = 0}$. This means first taking the gradient with respect to $\Delta \theta$, and then evaluating it at $\Delta\theta = 0$: 


$$
\nabla_{\Delta \theta} \ f_\theta(\Delta\theta)=\nabla_{\Delta \theta}\sum_{x\in \mathcal{X}}P_{\theta+\Delta\theta}(x)\log \frac{P_{\theta+\Delta\theta}(x)}{P_{\theta}(x)}
$$
Since the gradient is linear, we can move it inside the sum: 


$$
= \sum_{x\in \mathcal{X}}\nabla_{\Delta \theta}\ [P_{\theta+\Delta\theta}(x)\log \frac{P_{\theta+\Delta\theta}(x)}{P_{\theta}(x)}]
$$
We can then use the product rule for gradients $\nabla (fg) = f\nabla g + g\nabla f$, since the probability distributions inside the KL divergence are a scalar field with respect to $\Delta \theta$, and use the properties of the logarithm, and algebraic manipulation, to see that: 

$$
\begin{align*}
\nabla_{\Delta \theta} f_\theta(\Delta\theta)\Big|_{\Delta\theta = 0} 
&= \left[ \sum_{x\in \mathcal{X}} \nabla_{\Delta \theta} \left( P_{\theta+\Delta\theta}(x)\log \frac{P_{\theta+\Delta\theta}(x)}{P_{\theta}(x)} \right) \right]_{\Delta\theta = 0} \\
&= \left[ \sum_{x\in \mathcal{X}} \left( P_{\theta+\Delta\theta}(x) \nabla_{\Delta \theta} \left[ \log \frac{P_{\theta+\Delta\theta}(x)}{P_{\theta}(x)} \right] + \log \frac{P_{\theta+\Delta\theta}(x)}{P_{\theta}(x)} \nabla_{\Delta \theta} P_{\theta+\Delta\theta}(x) \right) \right]_{\Delta\theta = 0} \\
&= \left[ \sum_{x\in \mathcal{X}} \left( P_{\theta+\Delta\theta}(x) \cdot \frac{\nabla_{\Delta \theta} P_{\theta+\Delta\theta}(x)}{P_{\theta+\Delta\theta}(x)} + \log \frac{P_{\theta+\Delta\theta}(x)}{P_{\theta}(x)} \nabla_{\Delta \theta} P_{\theta+\Delta\theta}(x) \right) \right]_{\Delta\theta = 0} \\
&= \left[ \sum_{x\in \mathcal{X}} \left( 1 + \log \frac{P_{\theta+\Delta\theta}(x)}{P_{\theta}(x)} \right) \nabla_{\Delta \theta} P_{\theta+\Delta\theta}(x) \right]_{\Delta\theta = 0} \\
&= \sum_{x\in \mathcal{X}} \left( 1 + \log \frac{P_{\theta}(x)}{P_{\theta}(x)} \right) \nabla_\theta P_\theta(x) \\
&= \sum_{x\in \mathcal{X}} (1 + 0) \nabla_\theta P_\theta(x) \\
&= \sum_{x\in \mathcal{X}} \nabla_\theta P_\theta(x) \\
&= \nabla_\theta \sum_{x\in \mathcal{X}} P_\theta(x) \\
&= \nabla_\theta (1) \\
&= \mathbf{0}
\end{align*}
$$

This means that the first linear term is also zero! This leaves us with the second order term, where we evaluate: 


$$
 \frac{1}{2}\Delta\theta^T\nabla^2_{\Delta\theta}f_{\theta}(0)\Delta\theta
$$
The term in the middle is the hessian of the function $f_\theta$.  Since the [[Hessian is the Jacobian of the Gradient]], we can take the Jacobian of the gradient we calculated, prior to evaluating it at $\Delta \theta = 0$, to find the hessian. This is because the gradient of the function $f$ is a vector valued function (a vector field): 

$$
\sum_{x\in \mathcal{X}} \left( 1 + \log \frac{P_{\theta+\Delta\theta}(x)}{P_{\theta}(x)} \right) \nabla_{\Delta \theta} P_{\theta+\Delta\theta}(x) 
$$



Comment: The Fisher Information is an expected value, since we are evaluating the inner part of the expected value, in the [[Kullback-Leibler Divergence]] definition. While taking gradients with respect to parameters, using the [[Chain rule of Probability]] or [[Chain rule for Relative Entropy]] entails that its gradient is equal to the gradient of the [[Conditional Fisher Information]].