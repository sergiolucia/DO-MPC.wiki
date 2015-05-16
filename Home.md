# Welcome to the DO-MPC wiki!

<img src="https://github.com/sergiolucia/DO-MPC/blob/master/documentation/logo_v1.png" width="200" alt="A view of Earth from space." 
  align="right">
DO-MPC is a set of Python scripts for the easy, efficient and modular implementation of Nonlinear Model Predictive Control (NMPC) and in particular of Robust NMPC methods. DO-MPC divides the implementation of an NMPC controller into four modules (_model, optimizer, observer and simulator_). With this classification the implementation of a new NMPC requires only the redefinition of the corresponding module. In addition we provide automatic design of a multi-stage NMPC algorithm to consider explicitly uncertainty in the model.   

DO-MPC strongly relies on third-party software. Especially the whole code is based on the use of [CasADi](https://github.com/casadi/casadi/wiki) for the formulation of the problem and on [IPOPT](https://projects.coin-or.org/Ipopt) for the solution of the resulting nonlinear programming problems.

It has been developed by Sergio Lucia, Alexandru Tatulea-Codrean and Sebastian Engell during the time working at the Chair of Process Dynamics and Operations at TU Dortmund, Germany.
<BR>
# Installation Instructions
1. Install the required third party-software: CasADi, Python, IPOPT. The easiest way is to install a precompiled version of CasADi (see [CasADi Installation Instructions](https://github.com/casadi/casadi/wiki/InstallationInstructions))

2. Download DO-MPC (`git clone https://github.com/sergiolucia/DO-MPC do-mpc`)

3. Test the examples (`python do-mpc/examples/test_all.py`)

# Citing DO-MPC
If you use DO-MPC for published work please cite it as:

S. Lucia, A. Tatulea-Codrean, C. Schoppmeyer, and S. Engell.  Fast, Efficient and Sustainable Development of Robust NMPC Solutions. Submitted to _IEEE Transactions on Control Systems Technology_, 2015.
# Get Started in 60 Minutes
1. Write the model equations in the file `model_template.py_`
2. Describe the Optimal Control Problem (OCP) in the file `model_template.py`. The OCP description contains:
    - Initial Condition
    - Cost function
    - Constraints
3. Describe the controller parameters in the file `template_optimizer.py`
4. Describe the simulator parameters in the file `template_simulator.py`
5. Describe the observer in the file `template_observer.py`
6. Choose the plotting of the results by modifying `template_plotting.py`
7. Run DO-MPC using `python do-mpc.py`