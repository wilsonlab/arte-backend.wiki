Install ARTE from https://github.com/wilsonlab/arte-backend

In your home directory, make a file /.arte-ephys/ and put arte_session_default.conf in that file.
Then determine if you want the 1 card or 2 card setup file and copy that file into your /.arte-ephys/ directory.

There are two versions of the arte_setup_default.conf files. If throwing an error, check your file, it should have in_filename and raw_dump_name as none

Build using build.sh file 