Occasionally the practise of renaming the camel-case filenames to lowercase is questioned when someone notices either a note in the commit log, like [hb-- commented on 5d5e9ec](https://github.com/endlesssoftware/sqlite3/commit/5d5e9ece60f3a9abdfa02c512236e512a54ed59d#commitcomment-4151647) or after reading [[Merging a New Release]] which include a command to explicitly do so.

    rename 'y/A-Z/a-z/' *

The reason for this is because SQLite3 for OpenVMS is developed on OpenVMS.  However, the git repository is maintained from a GNU/Linux system.  The problem here is that the version of TCP/IP Services for OpenVMS used as the NFS client does not cope well with camel-case file names.

For example, take the module sqliteInt.h (renamed to [sqliteint.h](https://github.com/endlesssoftware/sqlite3/blob/master/sqliteint.h)).  When viewed from GNU/Linux, the files looks like this:

    dockmaster_pts/0> ls -lsah sqliteInt.h
    148K -rw-rw-r-- 1 tsneddon tsneddon 145K Sep 23 10:35 sqliteInt.h

However, when looking at that same file from OpenVMS, which has mounted the directory containing sqliteInt.h via NFS, we get the following:
   
    bender_VTA131> dir sqliteint.h
    %W, no files found

The reason is, because the version of NFS in use at Endless Software Solutions has some [annoying filename translation rules](http://h71000.www7.hp.com/doc/73final/6526/6526pro_048.html#trans_appendix) that come in to play when the filename contains capital letters.

    bender_VTA131> dir sqlite$i$nt.h

    Directory MG_SRC:[SQLITE3]

    SQLITE$I$NT.H;1                            290/290       23-SEP-2013 10:35:24.263

Now, it might be said that the build descriptions could be changed to support the ''$''-signs that appear in the filenames.  However, if the source is downloaded in a compressed archive and unpacked on an OpenVMS system, the UNZIP or VMSTAR utility will use a much more sane translation method.

There are plans for an OpenVMS git client based around a port of libgit2.  However, this is still some ways off.  Once this has been completed, the filenames will be renamed to match their official counterparts.