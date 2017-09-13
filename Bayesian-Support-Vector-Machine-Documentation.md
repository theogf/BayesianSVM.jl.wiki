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
Where `X_training` is a `Array{Float64,2}` object of dimensions (#Samples,#Features) and `y_training` is a label vector of {-1,1}

Finally run the training with : 
```
BSVMModel.Train()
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
#### HyperParameter, Kernel and Inducing Points Options
* `γ::Float64` Sets the noise level (for both linear and non-linear case), γ has to be positive. _default:1e-3_
* `kernels::Array{Kernel,1}` Kernel function using a personal implementation of the kernels, will be changed for a more general form in the future. (if no kernel is given, a rbf kernel of lengthscale 1 will be set) _default:0_
* `autotuningfrequency::Int64` set the number of iterations between each hyperparameter optimizations. _default:10_
* `τ_Θ::Int64, κ_Θ::Float64` Determine the learning rate of the hyperparameter gradient updates : (1+τ_Θ)^-(κ_Θ). _default:100,1.0_
* `m::Int64` Number of inducing points, will be corrected if not set correctly. _default:0_
#### Stochasticity options (only valid if `Stochastic==true`)
* `batchSize::Int64` Size of the minibatches used to update the model. _default:-1_
* `τ_s::Int64, κ_s::Float64` If the adaptive learning rate is not enabled, the learning rate is set as (1+τ_s)^-(κ_s). _default:100,1.0_
#### Debugging and visualizations options
* `β_init::Array{Float64,1}` Initialization of the mean of the variational distribution. _default:[0]_
* `VerboseLevel::Int64` Level of message display from 0 to 3. Default is 0 and will not display anything. _default:0_
* `Storing::Bool` Enable the storage of informations during the training for future debugging and visualizations. _default:false_
* `StoringFrequency::Int64` Set the number of iterations between every save of the data. _default:1_

### Obtain Predictions

Once the model has been trained, one can simply make predictions on data of the same dimension by doing
```
y_predict = BSVMModel.Predict(X_test)
```
Not that to get the actual label one needs to take the sign of this prediction `sign(y_predict)`
To get the probability estimation of `y_predict==1` :
```
y_prob = BSVMModel.PredictProba(X_test)
```
Which will give a vector of values between 0 and 1

### Plot Training Evolution

If the option `Storing` has been enabled, it is possible to visualize the evolution of the ELBO and the parameters with
```
BSVMModel.Plotting(;s::String)
```
Where `s` is the option wanted to plot, among : "All", "dELBO" for ELBO derivatives, "Mu" for the norm of the mean, "Autotuning" for the evolution of the hyperparameters , and "ELBO" for the evolution of the ELBO