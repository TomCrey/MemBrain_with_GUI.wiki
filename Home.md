# Welcome to the MemBrain wiki!
MemBrain is a Python program developed by TeamTomo, an open and collaborative platform (https://github.com/teamtomo/membrain-seg) for knowledge sharing in the cryo-electron tomography community. The Membrain-Seg part is a project for 3D membrane segmentation for cryo-electron tomography. This tool aims to segment membranes in 3D microscopic images for morphology, for example. To do this, users will need to supply one or more tomograms they wish to segment, as well as the latest trained model available here: . 


## 1. Installing MemBrain
To install MemBrain, Miniconda (https://docs.anaconda.com/miniconda/miniconda-install/) must first be installed, to enable the creation of the specific Conda environment. Once Miniconda has been installed, follow the installation instructions below in your terminal. First, clone the GitHub repository using the following commands: 
`git clone https://github.com/TomCrey/MemBrain_with_GUI.git`
`conda create --name MemBrain python=3.9`
`conda activate MemBrain`
`cd membrain-seg`
`pip install .`

**NOTE** : MemBrain-seg is now pip-installable. That means, you can install membrain-seg by typing
`pip install membrain-seg`


## 2. Launch the MemBrain GUI
There are 2 ways to launch the MemBrain GUI. The first is to manually activate the Conda cryocare_11 environment, then launch the pipeline with the command
`python .\MemBrain_pipeline.py`

The second is to simply launch the Bash file start_pipeline_MemBrain.sh with the command
`bash start_pipeline_MemBrain.sh`

The main advantage of the second option is that it automatically activates the correct Conda environment and deactivates it as soon as the GUI is closed.


## 3. Import data for Segmentation in MemBrain GUI
When you arrive at the GUI, you'll see 3 buttons. The first 2 are for importing your data into your file explorer. The first button (Import Tomograms to segment) is used to import the tomograms to be segmented. The second button (Import Model PATH) imports the PATH of the model already trained by the TeamTomo team.  However, you must first have downloaded the model via the following link https://drive.google.com/file/d/1tSQIz_UCsQZNfyHg0RxD-4meFgolszo8/view.

## 4. Segmentation with MemBrain GUI
Finally, the last button (Segment with MemBrain) launches the segmentation process. This step takes 8 passes on each tomogram, so it may take a little time depending on the number of tomograms you supply. 