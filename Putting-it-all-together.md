**getting multiple visualizers to run at once**

install GNU parallel:

     sudo apt-get install parallel

install xdotool with

    sudo apt-get install xdotool 

and wmctrl with

    sudo apt-get install wmctrl

to run 8 at once:

     seq 8 | parallel -n0 filename

//how do I get them to open in different places? how about insert ports?