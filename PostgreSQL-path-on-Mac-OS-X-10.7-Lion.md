PostgreSQL is installed by default so you want to make sure that the one you installed through brew is used instead. The OS X version of PostgreSQL is located at /usr/bin, but the brew's version is at /usr/local/bin. To use the brew version, update your path so that /usr/local/bin comes before /usr/bin. You can either put the following in your .bash_profile or .profile:

    export PATH=/usr/local/bin:$PATH

or modify the /etc/paths file so that /usr/local/bin comes before /usr/bin:

    /usr/local/bin
    /usr/bin
    ...

Source your profile file if you changed it or restart your shell session and the correct paths should be set.