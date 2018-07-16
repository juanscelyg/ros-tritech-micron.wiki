You must follow the different step to install and run correctly the package:

1. Follow the instructions in readme, writen by the authors until the compiling part.
2. After, run a TF node with the next configuration:
`rosrun tf static_transform_publisher 0 0 0 0 0 0 1 map my_frame 10`
3. To next, with the running part. 
Note: the port usually will be "/dev/ttyUSB0", but it will be different according to your computer configuration. For the frame case, use the frame named "my_frame"
4. To run rviz in another terminal, the next configuration is important. First, create a pointcloud where the information comes from the topic `/tritech_micron/scan`. And the TF from my frame or form your personal/private/latest frame. 
5. By last, you can change the sonar configuration using the information by the readme.