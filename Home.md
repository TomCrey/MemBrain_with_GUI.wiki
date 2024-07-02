# Welcome to the MemBrain wiki!
MemBrain is a Python program developed by TeamTomo, an open and collaborative platform (https://github.com/teamtomo/membrain-seg) for knowledge sharing in the cryo-electron tomography community. The Membrain-Seg part is a project for 3D membrane segmentation for cryo-electron tomography. This tool aims to segment membranes in 3D microscopic images for morphology, for example. To do this, users will need to supply one or more tomograms they wish to segment, as well as the latest trained model available here: . 


## 1. Installing MemBrain
To install MemBrain, Miniconda (https://docs.anaconda.com/miniconda/miniconda-install/) must first be installed, to enable the creation of the specific Conda environment. Once Miniconda has been installed, follow the installation instructions below in your terminal. First, clone the GitHub repository using the following commands: 
git clone https://github.com/teamtomo/membrain-seg.git
conda create --name MemBrain python=3.9
conda activate MemBrain
cd membrain-seg
pip install .
NOTE : MemBrain-seg is now pip-installable. That means, you can install membrain-seg by typing
pip install membrain-seg


## 2. Launch the MemBrain GUI


## 3. Import model for Segmentation in MemBrain GUI


## 4. Segmentation with MemBrain GUI

