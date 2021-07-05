# Instructions
In case of multi-robot experiments it is crucial to see what is happening during the experiments on the SW level and where (which robot) it has happened. To enable the user to monitor the swarm centrally, the agents can be connected to a Cloud Logging Instance and a dedicated Google Drive with a few steps.

**Please note that to download the key and client files you will need an admin password.**

## Enable Cloud Logging
To connect an agent to the cloud logging instance, I suppose you followed the previous instructions and you have a cloned repo. Download the [GKEY.json from the following folder](https://drive.google.com/drive/folders/1RqRngPgRqnq1QN7TzBiEE_Oybi_j-gjA?usp=sharing) and place it into the folder of the repository (same level as `setup.py`). Double-check that the name of the file is "GKEY.json". To use cloud logging pass the environmental variable `ENABLE_CLOUD_LOGGING=1` to one of the entrypoints of the stack (e.g. `ENABLE_CLOUD_LOGGING=1 vswrm-start-vision`).

## Enable Cloud Storage
To connect the agent to the central dedicated drive instance you need admin rights over the repo. In this case you fill find the client file here.
Download credentials.json file ([from this folder](https://drive.google.com/drive/folders/1RqRngPgRqnq1QN7TzBiEE_Oybi_j-gjA?usp=sharing)) in the `VisualSwarm/visualswarm/monitoring` folder of the project (monitoring submodule). 
* I suppose you already installed vswrm in a pipenv, hence you will have an entrypoint `vswrm-drive-auth`. 
* Run this entrypoint. 
* A new browser window will open. Copy and paste the link in the window to a **private window** and login to the client with `visualswarm.scioi`
* A successful authentication will then generate a token file in the same folder as the client file is located.

To save the input and the output of the robot after each successful run use the `ENABLE_CLOUD_STORAGE=1` env varaible and control the file naming with the `EXP_ID` and `ROBOT_NAME` variables. You will find the corresponding files in the Google Drive of visualswarm.scioi.