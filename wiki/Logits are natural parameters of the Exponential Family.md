Imagine we represent the function the neural network is parameterizing, as $f_{\theta}(\textbf{x})$, where $\textbf{X}$ is the input to the network. 

A distribution of the [[The Exponential Family]], has the following form: 


$$
p(\textbf{x}) = \exp(\eta^TT(\textbf{x})-A(\eta))
$$
and in the conditional form: 

$$
p(y|\textbf{x}) = \exp(\eta(\textbf{x})^TT(\textbf{x},y)-A(\textbf{x}))
$$
As you can see, for example, for the case of a classifier, the parameters of the distribution $\eta$ are a function of $\textbf{x}$, the input, written in $\eta(x)$. This leaves with a choice of how to represent this function. In the case of a neural network, this is simply done by making the network predict the natural parameters, meaning $f_\theta(x) = \eta_{\theta}(x)$. This is a case of [[Parameterized Parameters]]. 


What this reveals is that the 

# Updates are Exponential Tilts

We can show that doing a parameter update with a cross-entropy loss, is in the form of an [[Exponential Tilt]]. This exponential tilt, applies to the single $\textbf{x}$ for which we derived the label. This means that any update is an exponential family update, and hence the structure of the problem resides in how the natural parameters of the output distribution are modeled. 

