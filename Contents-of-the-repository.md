# Contents of the repository

## baxter_description
This ROS package is already present in the baxter_common meta package. It contains urdf, xacro files 
that build up the model of Baxter, needed for visualisation and simulation.

The package from this repository has additional files that add an Asus Xtion simulated sensor on one of the arms of the robot.

## pcd_cloud_saver
It contains functionalities used for saving a point cloud from the topic that the cloud is streamed on.
It is implemented as a ROS service that contains a ROS subscriber inside.

## bulb_processor
It contains functionalities used for processing the saved point cloud as well as their classification.

## conveyor_advance
A package containing a ROS service for advancing the conveyor belt in Gazebo.

## gazebo_models
The folder contains the Gazebo models needed to simulate the robot.

## baxter_gazebo
Package containing files needed for the simulation of the Baxter robot and the light bulb sorting demo.

## bulb_pomdpx_builder
A ROS package containing functionalities to build a pomdpx file, needed for despot, out of a list of points. Both single and multi observation pomdpx can be built.

## despot
It contains the DESPOT solver, adapted to the ROS environment.

## bulb_scanner
ROS package containing functionalities: to sample a points from the surface of a sphere, to build a graph out of the reachable valid points. Furthermore, functionalities to move the arms is also present. 



