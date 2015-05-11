**1.** Install freeGLUT and glew using 

     sudo yum install freeglut-devel glew-devel 

(or equivalent if switching to ubuntu, etc)

You need openGL version 2+ in order to run the spike viewer. As far as I can tell this isn't compatible with Centos 5 so you will likely need to compile and run on a different machine than you are running ARTE.


**2.** The build file for the spike visualizer is: 

     arte-backend/scripts/visualizer/SpikeViewer/buildLinux.sh

the build file creates an executable called SpikeViewer in the same folder

to test the spike viewer, run the SpikeViewer and arte-mock-data executable. make sure your SpikeViewer is set to get data from port 5228. (the data file is not uploaded on github, so find one somewhere)
         
    arte-backend/scripts/visualizer/SpikeViewer/arte-mock-data --format ArteOld --file path/to/data.tt --ip 127.0.0.1 --localport 5227 --destport 5228 --startTime 4492