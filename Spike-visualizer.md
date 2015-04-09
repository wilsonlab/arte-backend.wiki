**1.** Install freeGLUT and glew using 

     sudo yum install freeglut-devel glew-devel 

You need openGL version 2+ in order to run the spike viewer. As far as I can tell this isn't compatible with Centos 5 so you will likely need to compile and run on a different machine than you are running ARTE.

// right now I am getting an error on file scripts/visualizer/SpikeViewer/GlutViewer.cpp starting at line 32. commenting it out for now

**2.** The build file for the spike visualizer is: 

     arte-backend/scripts/visualizer/SpikeViewer/buildLinux.sh

the build file creates an executable called SpikeViewer in the same folder
