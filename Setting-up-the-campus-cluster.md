The [Illinois campus cluster](https://docs.ncsa.illinois.edu/systems/icc/en/latest/getting_started.html) should be the main platform for you to write and run the programs.   

# Connect to the campus cluster
Detailed guidance on connecting to the campus cluster can be found [here](https://docs.ncsa.illinois.edu/systems/icc/en/latest/getting_started.html) 

# Frequently used tools
Try to familiarize yourself with these tools. 
1. Text editing. `vim` is the text editor on most supercomputers. You may type `module load vim/8.1` to use a newer version of vim. Other text editors like `nano` are also available. 
2. Command line. `Bash` is the default command line language on the campus cluster.  
3. Job controlling. `Slurm` is the system that distributes the computing resources.   
4. Data transfer. `globus` provides a fast and reliable data transfer service. You would likely need it to download the TDDFT data from the materials data facilities.  The guidance of using `globus` on campus cluster can be found [here](https://docs.ncsa.illinois.edu/en/latest/common/transfer.html#globus). The Campus Cluster endpoint collection name is “Illinois Research Storage”. The TDDFT data can be downloaded from [2015 data](https://acdc.alcf.anl.gov/mdf/detail/schleife_accurate_atomistic_stopping_v1.1/) and [2018 data](https://acdc.alcf.anl.gov/mdf/detail/schleife2018_v1.1/).

# Setting the programming environment
Some of the commands that you used above might be needed every time you log in, hence it might be useful to export them in the `~/.bashrc`. 
In your `~/.bashrc`, consider appending the following at the end: 
```
module load vim/8.1
module load python/3.9.16
export PATH=$PATH:"$HOME/.local/bin"

export PYTHONPATH="PATH/TO/YOUR/VIRTUAL ENVIRONMENT/lib/python3.9/site-packages/":$PYTHONPATH
time find ./scratch/ -type f -exec touch {} + & # prevent the campus cluster from removing your files in the scratch folders by touching them
```
Note, you should change your `PATH/TO/YOUR/VIRTUAL ENVIRONMENT/` to the actual path. You might consider using `realpath venv`, if `venv` is in your current directory, to extract the path. 

# Setting up the Python environment 
Once connected to the campus cluster, you may consider typing `module load python/3.9.16` to use the newest Python version in the cluster. 

This program uses a combination of Python modules that might need a separate virtual environment. You can use `virtualenv` to create an isolated Python environment.
 1. Install by typing `pip install virtualenv --user`.
 1. Type `export PATH=$PATH:"/home/YOUR_NETID/.local/bin"`. You may consider include this command in your `~/.bashrc`.
 2. Create a new virtual environment by `virtualenv venv`. Replace `venv` with any descriptive name you want for your virtual environment.
 3. Activate your virtual environment `source venv/bin/activate`. Again replace `venv` by your virtual environment.
That's it. You may then install the Python modules in this isolated environment. Once done working with this virtual environment, you can type `deactivate` to exit. 
Alternatively, you may use `conda` if you are more familiar with it. 

# Installing the Python modules
Once activate your virtual environment, you may then install the Python modules needed for this project. You can create a file that contains all the necessary modules, for example, `requirement.txt`:
```
pymatgen
pandas
scikit-learn
tensorflow
keras
spglib
ase
mdf_forge
matminer
parsl
cvxopt
jupyterlab
h5py
tqdm
```
and then install them through `pip install -r requirements.txt`. 

# Running jupyter on the campus cluster
You might have to use a specific version of `urllib3==1.26.6`. You can install it by `pip install urllib3==1.26.6`. 
To make sure the jupyter can recognize your virtual environment, you need to type `python -m ipykernel install --user --name=venv`. Again, replace `venv` with the name of your actual virtual environment. 
1. Type `jupyter lab --no-browser --port=8888`. Replace `8888` with other port numbers if it is in use. You will get a link at the end `http://localhost:8888/?token=*******`.
2. Now open a new terminal and type `ssh -CY -t your_netid@cc-login.campuscluster.illinois.edu -L 8888:localhost:8888`. Remember to use a consistent port number. If you are using Windows, you can type `ssh -CY -L 8888:localhost:8888 YOUR_NETID@cc-login.campuscluster.illinois.edu`.
3. Now click the link `http://localhost:8888/?token=*******` and you should be able to connect to it in your browser.  
4. Once launching the jupyter, you should switch the kernel to the `venv`, so that jupyter can use your virtual environment. This [link](https://doc.cocalc.com/howto/jupyter-kernel-selection.html) might be useful. 

# Running jupyter on the compute nodes in the campus cluster
Some of the jupyter notebook might be computationally intensive. In this case, you might want to create an interactive job on the compute node. 
1. Submit an interactive job by `srun -p secondary-eth -t 4:00:00 -n 4 -c 1 --mem=16GB --pty /bin/bash`
2. `jupyter lab --no-browser --port=8888`, and get the link `http://localhost:8888/?token=*******`.
3. Open a new terminal and type `ssh -t your_netid@cc-login.campuscluster.illinois.edu -L 8888:localhost:8888 ssh ccc0043 -L 8888:localhost:8888`. Replace `ccc0043` with the actual name of the compute node you get. On Window, `ssh -CY -L 8888:localhost:8888 YOUR_NETID@cc-login.campuscluster.illinois.edu ssh -L 8888:localhost:8888 ccc0043`. Don't worry if you cannot actually `ssh` to the compute node. The link `http://localhost:8888/?token=*******` should be working now. 
