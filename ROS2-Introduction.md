## Basic Description
ROS is a Open Source infrastructure that is easily learned and ...

### Nodes
ROS is structured on the basis that one will create many modular nodes to execute functions. These nodes are connected by a number of different processes, Messages, Services and Parameters

### Messages

### Services

### Parameters

## Installation?

## Command Line Interface
ROS2 has a pretty good CLI that can be used to easily debug whether a your code is working properly. The following are a few ways that one can use it to debug.
- `ros2 --help` - Standard help interface.
- `ros2 topic list` - List which topics are currently being used.
- `ros2 topic echo _topic_name_` - Listen to the data being published on `_topic_name_`
- `ros2 topic pub /topic/name _message_type_ 'message data'` -Used to publish a one off message to a specific topic. Ex. `ros2 topic pub /chatter std_msgs/msg/String 'data: This is a test string'`
- `ros2 pkg list` & `ros2 pkg executables _pkg_name_` - Useful commands to see which packages are installed and which executables are associated with the a specified package.

See [official ROS2 CLI cheat sheet](https://github.com/ubuntu-robotics/ros2_cheats_sheet/blob/master/cli/cli_cheats_sheet.pdf) for some more examples.

#### 

## How to code this stuff:

### Nodes
#### Python
#### C++
### Messages
#### Python
#### C++
### Services
#### Python
#### C++
### Parameters
#### Python
#### C++

## References

