# Getting started with libratools and DevExDashboard.

## What is libratools?

[libratools](https://github.com/vincejstraub/developing-exploration-behavior/tree/master/Processing/libratools) is a python package to process animal movement trajectories in the form of a series of locations (as x, y coordinates) with times. It is designed primarily for quantitative biology research projects that involve processing high-throughput tracking data collected in a laboratory setting.

libratools does not provide functionality to label trajectories; it operates on existing trajectories which are sequences of (x, y, time) coordinates. It can be used with any x, y, times data but is specifically built for a production ready data pipeline built using the [loopbio motif video recording system](http://loopbio.com/recording/) and the [BioTracker](https://github.com/BioroboticsLab/biotracker_core) computer vision framework for visual animal tracking. It does, however, provide some functionality to generate random trajectories for simulation or testing of analyses. 

## What is DevExDashboard?

[DevExDashboard](https://github.com/vincejstraub/developing-exploration-behavior/tree/master/Processing/DevExDashboard) is a web-based dashboard based on Streamlit and libratools to monitor daily tracking activity of animal movement trajectories. While aimed at data recorded with a motif video recording system and tracked with BioTracker, it works with any x, y, time data. Currently it only supports data stored in CSV files. More information is provided in the application's [README.md](https://github.com/vincejstraub/developing-exploration-behavior/blob/master/Processing/DevExDashboard/README.md).

See [here](https://github.com/vincejstraub/developing-exploration-behavior/blob/master/Docs/how-to-load-DevExDashboard.mp4) for a video demo of how to load the dashboard, and [here](https://github.com/vincejstraub/developing-exploration-behavior/blob/master/Docs/how-to-use-DevExDashboard.mp4) for how to use the dashboard.

## Cloning the Repository

You can either download the repository as a zipped folder (see [here](https://confluence.atlassian.com/bitbucketserver/download-a-repository-archive-913477030.html) for instructions) or clone it using the command line (advised). You have two options to clone a repo using the command line.

1. You can clone the repository using HTTPS (**advised**), by clicking 📋 under "Clone with HTTPS".
2. Or you can use an SSH key, including a certificate issued by your organization's SSH certificate authority, by clicking use SSH, then click 📋.

After choosing a cloning methods, you need to open your terminal and change the current working directory to the location where you want the cloned directory, then run:

 `$ git clone git@github.com:username/developing-exploration-behavior.git` 

where username will be your GitHub username. 

## Usage 

To get started with using [libratools](https://github.com/vincejstraub/developing-exploration-behavior/tree/master/Processing/libratools) and [DevExDashboard](https://github.com/vincejstraub/developing-exploration-behavior/tree/master/Processing/DevExDashboard), simply follow the usage instructions contained in each application's respective README.md file. 

## Quick Start FAQs

**What does data processing mean in the context of libratools and DevExDashboard?**

Data processing is taken to be composed of two main stages: pre-processing and post-processing. Data pre-processing here denotes the typical process by which tracking data, CSV files, are transformed into the cleaned (x, y, t) format (e.g., missing data, outliers, or errors are detected and removed) via validation and aggregation. Whilst post-processing refers to summarization, the computation of summary statistics, which are useful for posterior analyses.

**Do I need to install the entire repository to use libratools and DevExDashboard?** 

No, you can also install both applications separately by following the installation guide contained in their respective README.md files. Note that libratools is a required package for DevExDashboard and hence will need to be installed. In general, if you wish to make use of DevExDashboard, it is strongly recommended that you install the entire developing-exploration-behavior repository, as detailed in the [repo-install-instructions](https://github.com/vincejstraub/developing-exploration-behavior/blob/master/Docs/repo-install-instructions.md).

**What does a production ready data pipeline built using motif and BioTracker look like?**

libratools and DevExDashboard are specifically built for the DevEx research project, which involves monitoring fish in several experimental tanks for up to 12 hours a day using a single camera per tank. That means a large amount of video data coming in (approximately 40GB or 2.600.000 frames per day). To automate the recording, storage, and tracking of videos, the project relied on a data pipeline built using the [loopbio motif video recording system](http://loopbio.com/recording/) and the [BioTracker](https://github.com/BioroboticsLab/biotracker_core) computer vision framework for visual animal tracking. Motif is offered as a complete system (software, camera, and computer together) and can be configured for single camera or multiple camera recording. BioTracker can be used to track each video chunk, individual MP4 files corresponding to single recordings generated by our motif. Tracking involves applying computer vision algorithms to label the recorded animal's motion history for the respective video chunk. After tracking, BioTracker outputs a trajectory (individual CSV file). A production ready data pipeline using motif and BioTracker therefore involves automating the process of generating MP4 recordings using motif and tracking each video recording using BioTracker so that one is left with individual trajectories that can be directly processed using libratools and visualized using DevExDashboard.



