**1.** Install freeGLUT and glew using 

     sudo yum install freeglut-devel glew-devel 

(or equivalent if switching to ubuntu, etc)

You need openGL version 2+ in order to run the spike viewer. As far as I can tell this isn't compatible with Centos 5 so you will likely need to compile and run on a different machine than you are running ARTE.


**2.** The build file for the spike visualizer is: 

     arte-backend/scripts/visualizer/SpikeViewer/buildLinux.sh

the build file creates an executable called SpikeViewer in the same folder
