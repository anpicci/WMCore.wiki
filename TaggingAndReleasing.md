It's suggested to start this procedure in a fresh new terminal/repository to avoid any surprises.
First, we clone the WMCore repository:
<pre>amaltaro@vocms022:/build/amaltaro $ git clone git@github.com:dmwm/WMCore.git && cd WMCore
</pre>

Then we use the **bin/buildrelease.sh** script to cut a tag, it will basically:
* update the CHANGES file with the last changes for that specific branch
* commit this file and create a new tag
* push these changes to the remote repository.

You can see the helper function with:
<pre>
amaltaro@vocms022:/build/amaltaro/WMCore $ sh bin/buildrelease.sh -h
Tag & build a WMCore/WMAgent release
buildrelease.sh [options]

options:
  -r <remote>       Remote repository to update, default to origin.
  -g <gitbranch>    Git branch to be tagged, default to master.
  -t <tag>          Tag name to be created.
  -h                Show this helper.
</pre>

If you are cutting a tag against the **master** branch, your command line
would be something like (don't forget updating your tag):
<pre>amaltaro@vocms022:/build/amaltaro/WMCore $ sh bin/buildrelease.sh -t 1.0.14.patch2
</pre>

the command above would create the 1.0.14.patch2 tag against the master branch,
which is the default in case you do not provide any branch. During the process,
it will open vi editor such that you can edit the CHANGES file. The CHANGES file
usually contain two commits per change (a merge and the actual commit). After you
are done with these changes, save and close the editor. It will then tag and push
this commit + tag to the remote repository.

In case you're tagging a specific branch, your command line would look like (don't
forget updating the branch and tag in the command line below):
<pre>
amaltaro@vocms022:/build/amaltaro/WMCore $ sh bin/buildrelease.sh -g 1.0.14_wmagent -t 1.0.14.patch2
</pre>

which would tag the 1.0.14_wmagent branch with a tag 1.0.14.patch2, CHANGES file
would be updated reflecting all changes made in this branch.

