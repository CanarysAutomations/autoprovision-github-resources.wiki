## How it works

The tool sends four requests to separate GitHub's api endpoints to create the respective Repository , provide access to the said repository to teams and create a project and project columns.

## Required Inputs

- GitHub Team Names for providing repository access
- Repository Name and description to be given
- Repository Permissions to be given
- Organization Name and GitHub PAT
- Project name to be added to the repository and the project column names

## Run with cmd

Download the exe [from here](https://github.com/CanarysAutomations/autocreate-github-resources/releases). Extract the exe's from **git-autocreate.rar** and run the **git-create.exe** from cmd. Provide the required inputs. The Team Names and the Project Column Names are array inputs and must given in the following format

Ex. Team 1, Team_2, Team-3 <br/>
Ex. ToDo, Doing, Done

![img](./images/git-create-window.png)

### Project Columns

By default **ToDo**, **In Progress** and **Done** columns will be added to the project if no parameters are given when executing the script. The Column names can be changed by adding new column names in Columns Parameter.

### Note

- Only one repository permission parameter is accepted. Another script can be used to vary the permissions
- The Project Columns Will be added with no automation enabled

