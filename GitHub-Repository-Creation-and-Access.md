## How it works

The tool sends four requests to separate GitHub's api endpoints to create the respective Repository , provide access to the said repository to teams and create a project and project columns. The teams and team-permissions data are pulled from a pre-written excel file.

## Required Inputs

- GitHub Team Names for providing repository access
- Repository Name and description to be given
- Organization Name and GitHub PAT
- Project name to be added to the repository and the project column names
- Excel File to contain Team names and the permissions mapped out to each team

## Excel Source

To enable multiple team access with varying permissions, create an excel file listing the teams and the access levels to be be given for the repository. The tool will look for this excel file and provide the repository access to the listed teams. Please check below for a sample

### Sample Excel File

![img](./images/excel-window.png)

## Run with cmd

Download the exe [from here](https://github.com/CanarysAutomations/autocreate-github-resources/releases). Extract the exe from **git-autocreate.rar** and run the **git-create.exe** from cmd. Provide the required inputs. 


![img](./images/git-create-window.png)

### Project Columns

A Basic Kanban board will be created for the repository when the project columns input is specified. Any automation will have to be enabled manually.


