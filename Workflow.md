![Workflow](https://github.com/wmo-im/docs/blob/master/workflow.png)

The diagram above explains how your planned improvements on the WMDS Code tables find their way to the Codes registry.
 
Assume, that you want to propose a new entry to code table 2-02. 

First of all, you need to discuss your idea with the other task team members. You can do this in an issue (see [here](https://github.com/wmo-im/wmds/wiki/How-to-create-a-new-issue) for an explanation of this first step). Basically, an issue is a container for the discussion and approval of a change. For issues which need to be discussed by the team a deadline of 30 days should be set. Once the change is approved by the task team or the deadline has passed the issue will be implemented in the code tables itself. 
For that, we need to understand the meaning of the different branches: 
1.	Master: This is the back-up branch. We do not touch that branch until we are doing a new release.
2.	Feature branches: These branches are used to implement changes discussed in a specific issue and therefore carry the number of the corresponding issue in the name. It is called feature branch since we implement a specific feature (the change discussed in the issue) on it.
3.	Development branch: All feature branches will be merged to the development branch if they are ready. 

Now, we are ready to create a new feature branch and add the new entry in table 2-02 on that feature branch (see [here](https://github.com/wmo-im/wmds/wiki/How-to-create-a-new-branch) for an explanation how to create a branch and [here](https://github.com/wmo-im/wmds/wiki/How-to-work-on-the-Codetables) for an explanation how to edit a table). Once this is done and everybody is happy with the result, the co-chars, with delegation to Nina and to the Secretariat/WIGOS-PO close the issue and merge the feature branch into the development branch. 

The time might come, when the deadline for the fast-track procedure arrives. Now, the development branch will be merged to the master and a new release will be created from the master. The releases can be found [here](https://github.com/wmo-im/wmds/releases). While the master changes over time, the releases are snapshots of the master at a certain time. These snapshots are kept and can be retrieved at any time if necessary. The new release can be submitted to the fast-track procedure or any other approval process. The releases are done by the Secretariat/WIS following consultation with the Co-Chairs and the WIGOS/PO.