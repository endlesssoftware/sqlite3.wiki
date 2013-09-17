This page documents the process of retrieving the latest SQLite and merging it into the OpenVMS code base.

The first step is to create a [new issue](https://github.com/endlesssoftware/sqlite3/issues/new) that covers the merge of the latest SQLite source code with the existing SQLite for OpenVMS code base.  For the examples in this wiki entry we will use issue [#19](https://github.com/endlesssoftware/sqlite3/issues/19), which covers the merge of sqlite3 3.8.0.2 into the existing code base, which is derived from 3.7.17.2.  This issue should be marked as an enhancement.

The first step is to create an orphaned branch to commit the latest SQLite source code into.  Do this by executing the following commands:

    git checkout master
    git checkout --orphan issue-19

    git rm -rf .

    git add .gitignore

    wget http://....sqlite3-preprocessed...zip
    unzip -jaa sqlite3-pre...zip
    rm sqlite3-pre...zip

    git add .
    git commit -m "Load official SQLite 3.8.0.2"

...pointer to blog about setting up NFS...
...show the commands used to create a blank branch, fetch unpack and commit the current sqlite3 release...

...always built from the the unsupported sqlite3-preprocessed-nnnn.zip kit...largely done because VAXC could not cope with the size of the amalgamated source file...

tidy this up and add to it as we go through the process of merging 3.8.0.2...the source file for the current release can be found here: http://sqlite.org/2013/sqlite-preprocessed-3080002.zip