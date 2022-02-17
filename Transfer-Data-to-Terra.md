To transfer BICCN data into Terra to run batch pipelines (existing or your own) or scalable Jupyter notebooks, start by going to the [NeMO archive](https://portal.nemoarchive.org). If you are in Terra, the NeMO archives can be found in the data library as a data set. Both navigating to NeMO through this link or going to NeMO data set in the [Terra Library](https://app.terra.bio/#library/datasets), will take you to the NeMO data portal. Search for data as detailed in this [wiki](https://github.com/BICCN/nemo-terra-cloud-computing/wiki), and then transfer data to Terra. The instructions below pick up at the last step shown in the ["Search for Data in the NeMO Archives" page](https://github.com/BICCN/nemo-terra-cloud-computing/wiki/Search-for-Data-in-the-NeMO-Archives).   

## Step 1. Transfer Data to Terra   
Continues the ["Search for Data in the NeMO Archives" page](https://github.com/BICCN/nemo-terra-cloud-computing/wiki/Search-for-Data-in-the-NeMO-Archives).   
Click on the shopping cart to view the contents of the shopping cart. You can transfer the files to Terra which includes metadata for leveraging pipelines.  

Click on the Terra button to transfer data. You may also optionally download the data and metadata with the download manifest option.   

[[site_figures/nemo_data_portal/transfer_data_terra.png]]

## Step 2. Select to Create or Use an Existing Workspace   

- If you have an existing workspace you want to append data, feel free to select an existing workspace.  
- If not, select the option to create a workspace. Before creating a workspace you will need to have a billing project available to you in Terra (to select in the create view). You either need to [create a billing project](https://support.terra.bio/hc/en-us/articles/360026182251-How-to-set-up-billing-in-Terra) or ask for access to an existing billing object. These costs are for charges from the underlying cloud computing platform (eg. computing, storage, and egress).   

[[site_figures/transfer_data_select_workspace.png]]

## Step 3. Fill Out Workspace Description   

Fill out the workspace name, select a billing project, and give an optional description. Workspace name and billing association will be permanent and not changeable (outside of deleting the workspace).  

[[site_figures/transfer_data_create_workspace.png]]

## Step 4. Completed Transfer and What is Next?   

Congratulations! You are done, now what?

- You have data, data is found under the data tab.   
  - "Files" goes directly to the files in the underlying storage, "Table" are metadata tables that can be used to run many pipelines at once. These are updated when outputs are made to link inputs and metadata to output files.   
- Workflows gives you access to workflows from Dockstore and from the Terra methods registry, feel free to import them into you workspace to use them. There are also curated workflows/analysis under the hamburger on the upper left and in the [library](https://app.terra.bio/#library/showcase). Here is some [workflow documentation](https://app.terra.bio/#workspaces/fc-product-demo/Terra-Workflows-Quickstart) to get started with workflows.   
- Notebooks are able to be added/turned on for your workspace to work with you data by cliking on Notebook Runtime at the upper right of your workspace.   
- Learn more in general about Terra at our [support environment](https://support.terra.bio/hc/en-us).  [A quick overview on some subjects can be found in these videos](https://www.youtube.com/playlist?list=PLh_zJaZ9uQ7P0w6bMLWgL8oDul2EiNlv6).   

[[site_figures/transfer_data_complete.png]]