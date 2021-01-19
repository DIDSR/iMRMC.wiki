iMRMC can be launched and run on the command line.
 
The software does the same processes as the Analysis All Modalities button. With this feature, users can also call iMRMC from other software.

### Windows 
User can launch and run iMRMC in command line by the following steps:
1. Open up the command window (cmd, terminal) or other compatible software.
2. Type the command `java -jar iMRMC-v4.0.3.jar full_path_input_file_name` and path. You may have to add the full path to iMRMC-v4.0.3.jar. You may have to contain the full-path file names in quotes. The output files will be saved in a new folder in the same directory as the input file. The name of this folder is built on the root of the input file name plus a time stamp.
3. The user can add a second argument after the input file to define directory to save the output files. If the full path is not specified, it will be relative to where the java command is executed.

### Linux
The instructions are the same as above except that it is necessary to manage the X11 server. We have had success with the following:
1. From the Linux command line, run `Xvfb :5 &`. This creates a fake X display in the background.
2. From the Linux command line, run `export DISPLAY=":5"; java -jar iMRMC-v4.0.3.jar input.imrmc`