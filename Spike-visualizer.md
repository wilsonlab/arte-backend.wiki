**1.** Install freeGLUT and glew using 

     sudo yum install freeglut-devel glew-devel 

**2.** The build file for the spike visualizer is: 

     arte-backend/scripts/spkLinuxBuild.sh

the build file creates an executable:

     arte-backend/scripts/arteSpikeViewer

and the files for the visualizer are in:

     arte-backend/src/visualizers/BasicSpikeViewer/