This page documents the process of retrieving the latest SQLite and merging it into the OpenVMS code base.

...pointer to blog about setting up NFS...

The first step is to create a [new issue](https://github.com/endlesssoftware/sqlite3/issues/new) that covers the merge of the latest SQLite source code with the existing SQLite for OpenVMS code base.  For the examples in this wiki entry we will use issue [#19](https://github.com/endlesssoftware/sqlite3/issues/19), which covers the merge of sqlite3 3.7.16.0 into the existing code base, which is derived from 3.7.15.2.  This issue should be marked as an enhancement.

The first step is to create an orphaned branch to commit the latest SQLite source code into.  Do this by executing the following commands:

    git checkout master
    git checkout --orphan sqlite-3.7.16.0
    git rm -rf .

Then, construct the URL of the pre-processed source archive from the SQLite site, the URL can be constructed like so:

    For SQLite 3.mm.nn[.ee]

    http://sqlite.org/yyyy/sqlite-preprocessed-3.zip

    yyyy  = the year of the release
    mm    = major version number
    nn    = minor version number
    ee    = edit (00 if not present)

So, for SQLite 3.7.16, the resulting wget command would look something like:

    wget http://sqlite.org/2013/sqlite-preprocessed-3071600.zip

Which would be followed by the remaining commands to commit the code to the repository.

    unzip -jaa sqlite-preprocessed-3071600.zip
    rm sqlite-preprocessed-3071600.zip
    git add .
    git commit -m "Load official SQLite 3.7.16.0"

Once the code is in the repository, merge in the master branch which consists of the previous official stable release from SQLite, plus the OpenVMS-specific modifications.

    git merge master

This is likely to produce a number of conflicts that will require human intervention to correct.  These are usually quite simple to resolve, just slightly time consuming.  A better way to do this is likely to take the SQLite fossil repository, convert it to a git repository and then merge.  However, the fossil repository includes the source code in its unpre-processed form.  Maybe a project for the future...
