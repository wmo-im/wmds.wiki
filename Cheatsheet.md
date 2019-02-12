# What is where? - Branches and Issues

The main components in GitHub are the issues and the branches: 

* The issues are the tasks, i.e. ‘add new entries in table 3-08’. They describe the problem which needs to be solved.

* The branches contain the tables. I.e. there we can implement the necessary changes to solve the problem. The folder _tables\_en_ contains the English version of the tables whereas the folder _tables_ contains the multilingual version which can't be edited in Excel. We basically work in the folder _table\_en_.

![Orientation in Github](https://github.com/wmo-im/docs/blob/master/fig2-github-orientation.png)

# Workflow

![Workflow](https://github.com/wmo-im/docs/blob/master/workflow.png)

The diagram above explains how your planned improvements on the WMDS Code tables find their way to the Codes registry.
 
Assume, that you want to propose a new entry to code table 2-02. 

First of all you need to discuss your idea with the other task team members. You can do this in an issue (see [here](https://github.com/wmo-im/wmds/wiki/How-to-create-a-new-issue) for an explanation of this first step). Basically, an issue is a container for the discussion and approval of a change. Once the change is approved by the task team it needs to be implemented in the code tables itself. 
For that, we need to understand the meaning of the different branches: 
1.	Master: This is the back-up branch. We do not touch that branch until we are doing a new release.
2.	Feature branches: These branches are used to implement changes discussed in a specific issue and therefore carry the number of the corresponding issue in the name. It is called feature branch since we implement a specific feature (the change discussed in the issue) on it.
3.	Development branch: All feature branches will be merged to the development branch if they are ready. 

Now, we are ready to create a new feature branch and add the new entry in table 2-02 on that feature branch (see [here](https://github.com/wmo-im/wmds/wiki/How-to-create-a-new-branch) for an explanation how to create a branch and [here](https://github.com/wmo-im/wmds/wiki/How-to-work-on-the-Codetables) for an explanation how to edit a table). Once this is done and everybody is happy with the result, it can be merged into the development branch. 

The time might come, when the deadline for the fast-track procedure arrives. Now, the development branch will be merged to the master and a new release will be created from the master. The releases can be found [here](https://github.com/wmo-im/wmds/releases). While the master changes over time, the releases are snapshots of the master at a certain time. These snapshots are kept and can be retrieved at any time if necessary. The new release can be submitted to the fast-track procedure or any other approval process.

# How to address problems and suggest changes to the Codetables

1.  Create an issue with a meaningful title and explain the problem. You can find a detailed instruction [here](https://github.com/wmo-im/wmds/wiki/How-to-create-a-new-issue).

**Important:** Create an issue for each required change or each small problem! Split up big problems into small pieces. 

2. Make a proposition how the problem can be solved and discuss it with the team on the issue-page here in Github.
 
3. Create a new branch starting from the master where this issue will be solved. You can find a detailed instruction how to create a new branch [here](https://github.com/wmo-im/wmds/wiki/How-to-create-a-new-branch).
The name of the branch should be issue\<number of issue\>. State in the issue that you created a branch and give the URL of the branch.

4. Make the changes on the branch on your local copy of the repository and commit them with a comment summarizing what you did. You can find a detailed instruction how to change a table [here](https://github.com/wmo-im/wmds/wiki/How-to-work-on-the-Codetables). Copy the commit number into the issue completed with a short explanation.

**Important:** Check the encoding of the CSV before you commit it. We only work with CSV in UTF-8.

**Generally:** Each issue is addressed individually and finally merged into the master. We can group the issues using labels.

**For an illustration and explanation how the workflow in this Github works, read [here](https://github.com/wmo-im/wmds/wiki/Workflow).**

![How changes are handeled in Github](https://github.com/wmo-im/docs/blob/master/fig3-github-issues-overview.png)