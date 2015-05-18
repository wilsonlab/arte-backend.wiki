**getting multiple visualizers to run at once**

install GNU parallel:

     sudo apt-get install parallel

install wmctrl with

     sudo apt-get install wmctrl

things I'm trying:

to run 8 at once:

     seq 8 | parallel -n0 filename

-- need to name each window differently so it can be moved separetely

can move windows with script in move.sh

-- need to combine scripts, and ability to insert ports