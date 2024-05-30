This wiki serves as a repo for different tools needed to develop the machine learning model of predicting the electronic stopping power. 
# Paper to read 
1. Data obtained from the real-time time dependent density functional theory https://link.aps.org/doi/10.1103/PhysRevB.91.014306
2. Machine learning model to predict the stopping power: http://arxiv.org/abs/2311.00787, along with https://github.com/globus-labs/stopping-power-ml

# Problems to explore
1. So far: only proton in Aluminum. How about proton in other materials, such as Si, and MgO? 
    1. Al is a metal; Si and MgO are semiconductor/insulator, the effect of bandstructure: 10.1016/j.commatsci.2018.03.064
    2. MgO has two different atoms. Update the featurizer?
2. What the error of ML model in predicting the Bragg's peak? If our predicted forces are off by a factor of 2, how would the Bragg's peak distribution change?
