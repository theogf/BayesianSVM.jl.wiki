## Welcome to the BayesianSVM.jl wiki!

## Installation

The BayesianSVM package is not official yet. To install it you need to run from Julia v>0.5
```
Pkg.clone("git://github.com/theogf/BayesianSVM.jl")
```
The package will automatically be installed as well as the dependencies.

## Using the package
To use the package call the package
```
using BayesianSVM
```
Then create a `BSVM` object that will contain both the data and the parameters : 
```
BSVMModel = BSVM(X_training,y_training;args)
```



### Training Parameters
One can personalize the model with the dictionnary `args` :
#### Method Selection
* `NonLinear::Bool` Make the model non-linear if true, a kernel function is then used. _default:true_
* `Sparse::Bool` Make the model use inducing points if true. _default:false_
* `Stochastic::Bool` Make use of the Stochastic Variational Inference technique, using mini-batches of data. _default:false_
* `AdaptativeLearningRate::Bool` Automatically adapt the learning rate of the stochastic updates, based on [**"An Adaptive Learning Rate for Stochastic Variational Inference"**](http://proceedings.mlr.press/v28/ranganath13.pdf) by Ranganath et al. (not used if method is not stochastic) _default:true_
* `Autotuning::Bool` Activate the automatic optimization of the hyperparameters. _default:false_
* `Intercept::Bool` For the linear model, adds an intercept if true. _default:true_
#### Convergence criteria
* `nEpochs::Int64` Set the maximum number of iterations. _default:2000_
* `ε::Float64` Set the convergence criteria (ELBO(t-1)-ELBO(t))/(ELBO(t-1)) < ε . _default:1e-5_
* `smoothingWindow::Int64` When using the stochastic version, convergence can be hard to reach, the ELBO is then averages over the past `smoothingWindow` to be smoothed and remove the noise effect. (will be improved in the future) _default:10_
### Obtain Predictions

### Plot Training Evolution