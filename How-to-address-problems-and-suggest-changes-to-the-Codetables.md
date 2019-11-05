1.  Create an issue with a meaningful title and explain the problem. You can find a detailed instruction [here](https://github.com/wmo-im/wmds/wiki/How-to-create-a-new-issue). 

If you need feedback from the team, add the label "discussion required" and add a deadline for the issue. Pick one of the following dates for your deadline: 31.01., 31.03., 31.05., 31.07., 30.09., 30.11.. There should be at least 1 month time until the next deadline. 

If it is a technical issue/typo and you don't need any feedback from the team, add the label "Technical change/Typo" and a deadline of one week.

**Note:** Everyone can suggest changes to the codelist, you don't have to be a member of the TT-WMDS. However, if you want to suggest a change make sure you study the instructions considering that here in the wiki in detail.

**Important:** Create an issue for each required change or each small problem! Split up big problems into small pieces. 

2. Make a proposition how the problem can be solved and discuss it with the team on the issue-page here in Github.
 
3. Create a new branch starting from the master where this issue will be solved. You can find a detailed instruction how to create a new branch [here](https://github.com/wmo-im/wmds/wiki/How-to-create-a-new-branch).
The name of the branch should be issue\<number of issue\>. State in the issue that you created a branch and give the URL of the branch.

4. Make the changes on the branch on your local copy of the repository and commit them with a comment summarizing what you did. You can find a detailed instruction how to change a table [here](https://github.com/wmo-im/wmds/wiki/How-to-work-on-the-Codetables). Copy the commit number into the issue completed with a short explanation.

**Important:** Check the encoding of the CSV before you commit it. We only work with CSV in UTF-8.

5. After the deadline (for issues with the label "discussion required") or immediately after its implementation on a feature branch (for technical changes/typos) the co-chairs with delegation to Nina and to the Secretariat/WIGOS-PO close the issues and merge the respective feature branch to the development branch.

**Generally:** Each issue is addressed individually and finally merged into the master. We can group the issues using labels.

**For an illustration and explanation how the workflow in this Github works, read [here](https://github.com/wmo-im/wmds/wiki/Workflow).**

![How changes are handled in Github](https://github.com/wmo-im/docs/blob/master/fig3-github-issues-overview.png)