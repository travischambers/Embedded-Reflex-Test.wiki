# How to Import the Project into Xilinx SDK

## Prerequisites
  1. You have have Xilinx SDK installed and licensed. We did ou development using Xilinx SDK 2015.
  2. Clone the Git repository to your local machine.

## Step By Step Guide on Importing the Project
  1. Open Xilinx SDK.
  2. Set the workspace to wherever you would like. We typically set the workspace to the location of the cloned repository.
  3. You should see a welcome screen like the one shown below:
      [[/img/how-to/sdk-import/sdk-welcome.PNG]]
  4. Simply close the "Welcome" tab, then click on File > Import > General > Existing Projects into Workspace as shown below:
      [[/img/how-to/sdk-import/sdk-import.PNG]]
  5. Highlight "Select root directory" and browse to the location of the repository. You should see 3 projects listed as shown below:
      [[/img/how-to/sdk-import/sdk-select-repo.PNG]]
  6. Make sure "Copy projects into workspace" is not checked, and click "Finish".

Now, you should be able to program the ZYBO board, and do development as normal within the Xilinx SDK.
