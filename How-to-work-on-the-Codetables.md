# Preface

* **Attention: We only work with CSV in UTF-8!**

* **For an illustration and explanation how the workflow in this Github works, read [here](https://github.com/wmo-im/wmds/wiki/Workflow).**

# How to work on a branch? – e.g. alter a table

1. Update your local repository (e.g. use sync or pull).

![local repository](https://github.com/wmo-im/docs/blob/master/fig6-github-local-repo.png)

2. Go to branches, choose the branch related to your issue, open folder "tables_en".

3. Open table in excel, if the table is not appropriately displayed, check your language settings (control panel-->region and language-->formats-->settings-->list separator).

![Table settings](https://github.com/wmo-im/docs/blob/master/fig7-github-table-settings.png)

4. Alter table, save as CSV (comma delimited).

5. Check in Notepad++ (or alternative editor) if the delimiter is correct and the encoding is UTF-8.

6. If you want to work on your document before ‘publishing it’ you can choose to make commits without syncing. This will allow you to have version control whilst keeping the changes local to your computer initially.

7. Push your local GitHub Repository to the online/published Repository (this can be done via sync on GitHub Desktop). 
Enter a short message, this message will be displayed on Github in two ways:

![Push1](https://github.com/wmo-im/docs/blob/master/fig8-github-push1.png)
![Push2](https://github.com/wmo-im/docs/blob/master/fig9-github-push2.png)



# How to compare a branch with the master in GitHub?

You want to see quickly what changes where made in this branch in comparison to the master: Go to the [GitHub repository](https://github.com/wmo-im/wmds), select the branch and open the folder tables_en.

![Comparison step 1](https://github.com/wmo-im/docs/blob/master/fig12-github-compare1.png)

Click on 'compare'. Now the changes  and the commits done to this branch are displayed.

![Comparison step 2](https://github.com/wmo-im/docs/blob/master/fig13-github-compare2.png)

The result will look similar as in this example:

![Comparison step 3](https://github.com/wmo-im/docs/blob/master/fig14-github-compare3.png)

**Attention**: If you compare two branches, then the base branch will be as it was in the beginning (ignoring the changes you commited since then).