\# Branching Exercise – JV Imperial



\- \*\*What git command creates a branch?\*\*  

&nbsp; `git checkout -b <branch-name>` creates and switches to a new branch in one step.



\- \*\*What is the difference between a fast-forward and a recursive merge?\*\*  

&nbsp; A fast-forward merge happens only when the main branch hasn’t changed while the new branch was being worked on, so Git simply moves the pointer forward.  

&nbsp; A recursive merge is used when both branches have new commits that need to be combined.



\- \*\*What git command changes to another branch?\*\*  

&nbsp; `git checkout <branch-name>` lets you switch from your current branch to a different one.



\- \*\*What git command deletes a branch?\*\*  

&nbsp; `git branch -D <branch-name>` permanently deletes a branch, even if it hasn’t been merged.



\- \*\*How do merge conflicts happen?\*\*  

&nbsp; Merge conflicts occur when Git can’t automatically decide which version of a file to keep because both branches made different edits to the same part of the file.



