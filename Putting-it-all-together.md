**getting multiple visualizers to run at once**

install GNU parallel:

     sudo apt-get install parallel

install wmctrl with

     sudo apt-get install wmctrl

things I'm trying:

to run 8 at once:

     seq 8 | parallel -n0 filename

//how do I get them to open in different places? how about insert ports?

can move windows with script in move.sh but isnt working for spike viewer windows