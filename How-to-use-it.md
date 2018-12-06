# How to use it
It is assumed that all the required components are installed, the required packages are in your catkin workspace and there are no build errors.

## Running the demo in Gazebo

### Steps
* Set the ''**your_ip**'' field with the ip of the machine in the baxter.sh file
* Open a new terminal and run **./baxter.sh sim**
* Start the gazebo simulator with **roslaunch baxter_gazebo baxter_conveyor.launch**, depending on the manchine it may take a while to start
* Tuck the arms of Baxter: in an new terminal run **./baxter.sh sim** and then **rosrun baxter_tools tuck_arms.py -u**
* Start each of the following services individually or in a launch file:
   * Launch file: open a new terminal, run **./baxter.sh sim** and then **roslaunch despot despot.launch**
   * Start each component individually: Open a new terminal for each component and in each of them type **./baxter.sh sim** and then the following commands **rosrun bulb_processor multi_classification_server**, **rosrun pcd_cloud_saver save_server**, **rosrun bulb_scanner move_server.py**, **rosrun conveyor_advance server.py**

* Start the despot node, in a new terminal, after running **./baxter.sh sim** type **rosrun despot bulb_test**

## Running the demo on a real robot

### Steps
* Start the Baxter robot
* Start the services either individually or in a launch file:
   * Launch file: open a new terminal, run **./baxter.sh** and then **roslaunch despot despot.launch**
   * Start each component individually: Open a new terminal for each component and in each of them type **./baxter.sh** and then the following commands **rosrun bulb_processor multi_classification_server**, **rosrun pcd_cloud_saver save_server**, **rosrun bulb_scanner move_server.py**, **rosrun conveyor_advance server.py**

### Creating your custom datasets and probability distributions

* Start the gazebo simulator as presented above
* Start the the cloud saver service: in a new terminal run **./baxter.sh sim** and then **rosrun pcd_cloud_saver save_server**
* Start the bulb scanning service: in a new terminal run **./baxter.sh sim** followed by **rosrun bulb_scanner server.py**
* Call the bulb scanning service either from a client or from a new terminal: run **./baxter.sh sim** followed by **rosservice call /bulb_scan "center:
  position:
    x: 0.0
    y: 0.0
    z: 0.0
  orientation:
    x: 0.0
    y: 0.0
    z: 0.0
    w: 0.0
radius:
  data: 0.0
nr_of_points:
  data: 0"**, fill in with the custom values.
The robot will sample a number of points from the surface of a sphere with a specified radius and centered at **position**, it will test the rechabilility of each point and will create a graph out of them, it will further create 10 scans from each valid point
* Prepare your models for classification by taking a glance: [here](http://www.pointclouds.org/documentation/tutorials/vfh_recognition.php). Copy your models in the **bulb_processor/model** folder
* If your data set is prepared you can run in a new terminal: **rosrun bulb_processor classification_server**
* A POMDPX file can be created with the following command executed in a new terminal: **rosrun bulb_pomdpx_builder cardinal_pomdox_builder.py** 






