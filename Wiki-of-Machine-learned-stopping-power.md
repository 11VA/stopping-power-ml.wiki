This wiki serves as a repo for different tools to develop the machine learning model for predicting electronic stopping power. 
# Paper to read 
1. Data obtained from the real-time time-dependent density functional theory https://link.aps.org/doi/10.1103/PhysRevB.91.014306
2. Machine learning model to predict the stopping power: http://arxiv.org/abs/2311.00787, along with https://github.com/globus-labs/stopping-power-ml

# Problems to explore
1. So far: only proton in Aluminum. How about proton in other materials, such as Si, and MgO? 
    1. Al is a metal; Si and MgO are dielectrics, the effect of bandstructure: [10.1016/j.commatsci.2018.03.064](https://www.sciencedirect.com/science/article/abs/pii/S0927025618302234)
    2. MgO has two different atoms. Update the featurizers?
2. What is the error of the ML model in predicting Bragg's peak? If our predicted forces are off by a factor of 2, how would Bragg's peak distribution change?
