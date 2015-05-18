**getting multiple visualizers to run at once**

install GNU parallel:

     sudo apt-get install parallel

install wmctrl with

     sudo apt-get install wmctrl

things I'm trying:

to run 8 at once:

     seq 8 | parallel -n0 filename


can move windows with script in move.sh

-- need to combine scripts, have multiple windows open, and ability to insert ports