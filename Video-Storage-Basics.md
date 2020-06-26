# What You Will Learn
In this tutorial, you will learn the basics of where NASH stores videos and how to upload videos for use in NASH.

# Overview
NASH uses Azure Blob Storage for storing and loading videos. For an overview of Azure Blob Storage, check out the video below.

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/fQwxPqYIUfI/0.jpg)](https://www.youtube.com/watch?v=fQwxPqYIUfI)

# Azure Blob Storage Basics
1. A single Azure Blob Storage account can have one or more _**containers**_.
2. A single container can have one or more _**folders**_.
3. A single folder can have one or more videos.
4. In Azure, files such as videos, are often referred to as _**blobs**_.

## Example
Consider an analyst that had access to a variety of videos of vehicle traffic from various parts of the world. The analyst wants to leverage NASH to find similarities in traffic patterns across all of these videos. To get started:
1. The analyst creates a container in Azure Blob Storage named UNITED_STATES.
2. The analyst creates a container in Azure Blob Storage named EUROPE.
3. The analyst creates a container in Azure Blob Storage named SOUTH_AMERICA.
4. In the UNITED_STATES container, the analyst creates folders named KENTUCKY, WASHINGTON, NEW YORK, TEXAS, CALIFORNIA, and OKLAHOMA.
5. In the EUROPE container, the analyst creates folders named ENGLAND, IRELAND, and ROMANIA.
6. In the SOUTH_AMERICA container, the analyst creates folders named COLUMBIA.
7. In each of the folders, the analyst uploads the geographically relevant videos.

# Creating Containers & Uploading Videos
For a tutorial on creating containers and uploading videos to those containers, check out this [Microsoft quickstart](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-portal).
