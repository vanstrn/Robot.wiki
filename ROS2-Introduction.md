## Basic Description
ROS is a Open Source infrastructure that is easily learned and ...

### Nodes
ROS is structured on the basis that one will create many modular nodes to execute functions. These nodes are connected by a number of different processes, Messages, Services and Parameters

### Messages

### Services

### Parameters

## Installation?
- For system install follow instructions [here](https://index.ros.org/doc/ros2/Installation/)
- ROS2 can also be reliably run inside of a Docker image. Use one of the images present in this repo.
## Command Line Interface
ROS2 has a pretty good CLI that can be used to easily debug whether a your code is working properly. The following are a few ways that one can use it to debug.
- `ros2 --help` - Standard help interface.
- `ros2 topic list` - List which topics are currently being used.
- `ros2 topic echo _topic_name_` - Listen to the data being published on `_topic_name_`
- `ros2 topic pub /topic/name _message_type_ 'message data'` -Used to publish a one off message to a specific topic. Ex. `ros2 topic pub /chatter std_msgs/msg/String 'data: This is a test string'`
- `ros2 pkg list` & `ros2 pkg executables _pkg_name_` - Useful commands to see which packages are installed and which executables are associated with the a specified package.

See [official ROS2 CLI cheat sheet](https://github.com/ubuntu-robotics/ros2_cheats_sheet/blob/master/cli/cli_cheats_sheet.pdf) for some more examples.

## How to code this stuff:

### Nodes
#### Python
1. Begin by creating a node and defining the functions.
```
import stuff

class ExampleNode(Node):
    def __init__(self):
        super().__init__('example_node')
        # Initializing the Parameters and all the IO of the Node
    def callback1(self,data):
        # Creating a callback to execute when a message is received
    def function(self,args):
         #Define a function to do something

def main(args=None):
    # Starting the node
    rclpy.init(args=args)
    node = ExampleNode()
    rclpy.spin(node)
    # Destroy the node explicitly if Node self-terminates
    minimal_publisher.destroy_node()
    rclpy.shutdown()
```
2. Define how the node is called in ROS2. A common way is to make it an executable.

Add a new line to console_scripts in `setup.py`.
```
... 
'console_scripts': [
            'executable_1 = path.to.file.file_name:main',
            'executable_2 = path.to.file2.file_name2:main',
        ],
...
```
Add dependencies to `package.xml`.
```
...
<exec_depend>python_package_dependency</exec_depend>
...
```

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

