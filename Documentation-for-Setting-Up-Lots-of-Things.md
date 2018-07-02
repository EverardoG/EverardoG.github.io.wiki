# This is where you will find lots of documentation for how to set up the powerful combination of ROS, Gazebo, Python, and simulated computer vision for an AR Drone. All of the setups assume that you have Ubuntu running on your laptop after coming out of Software Design. (This will also serve as a reminder of what I've figured out so far and what I haven't)

## Setting up ROS
ROS is short for Robot Operating System. The purpose of ROS is to make it easier for all of the different sensors and actuators on a robot to communicate. You can go [here](http://wiki.ros.org/kinetic/Installation/Ubuntu) to install ROS Kinetic on Ubuntu. All you have to do is follow the instructions and ctrl-shift-c and ctrl-shift-v all the commands into your terminal. Make sure to get the full install.

## Setting up Catkin
Catkin is something called a "build system". Essentially people will create add ons to ROS (called "packages") that add in some new functionality. They then put it on the world wide web for others to use. However, once downloaded, you still have to run some code in the package to get it up and running properly. That's where Catkin comes in. Catkin "builds" or less abstractly, sets up this ROS add on so you can use it. Just follow the instructions on the website and copy paste things into your terminal. [Get catkin here.](http://catkin-tools.readthedocs.io/en/latest/installing.html#installing-on-ubuntu-with-apt-get)

## Setting up Gazebo
Gazebo makes it possible for us to have a simulated world for robots to play around in. Running Gazebo will create a Gazebo server and a Gazebo client on your laptop. The Gazebo Server is actually running the simulation, and I think you can only run one at a time. However, the Gazebo Client lets you visualize and interact with the simulation. You can open as many of these as want. When you install it, do the easy peasy default installation if possible. [Installation is here.](http://gazebosim.org/tutorials?tut=install_ubuntu&cat=install)

