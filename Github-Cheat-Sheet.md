To clone github to your personal web space:
> cd /var/www/yourname

> git clone git@github.com:ZairaRiv/ESNS.git .    <-- don't forget this dot!!

To get status
> git status

To add a new file to the project and mark for upload
> git add <filename>

> git commit -m "a message explaining what I've done"

> git push 

Get updates
> git pull

Add all files
> git add -A

Create branch:  
> git checkout -b newBranch
	• This is shorthand for 
		○ git branch newBranchName
		○ git checkout newBranchName

To switch back to the master branch
> git checkout Master

Merge branch back in
> git checkout master
> git merge newBranchName

More:
https://www.youtube.com/results?search_query=quick+github+tutorial