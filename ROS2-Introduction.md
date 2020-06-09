## Basic Description
ROS is a Open Source infrastructure that is modular and easily implemented if set up properly.

## Terminology and Concepts
- _Nodes_ - 
A node is a piece of code that will accomplishes a specific function. ROS is structured on the basis that one will create many modular nodes to solve different parts of the overall task. These nodes are connected by a number of different processes: Messages, Services and Parameters.
- _Messages_ - 
A message is a structured piece of data that is sent between different nodes. This is the main way information is shared between nodes in ROS. Messages types are defined beforehand and have to conform to the defined structure.
- _Topic_ - 
A topic is a channel which is used to pass messages a specific message type. This is the primary way to control how information is passed between different nodes. 
- _Subscribing/Publishing_ -
Subscribing is the act when a node actively requests information from a specific topic. Publishing is sending a message on specific topic.
- _Services_ -
A service is call/return based method, which operates similar to a message. Data is sent on a specific service topic and it expects a defined return signal.
- _Parameters_ -
Parameters are a way to control a Node's functionality from the outside.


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

### Node in Python
1. Begin by creating a node and defining the functions. Below shows an basic example node:
```
import rclpy
from rclpy.node import Node
#Importing specific messages that are used in the node. 
from geometry_msgs.msg import Twist
from sensor_msgs.msg import Joy

class ExampleNode(Node):
    def __init__(self):
        super().__init__('example_node')
        #Creating a subscriber which reads Joy messages from the topic joy. When read it will execute the subscription_callback with the data.
        self.subscriber = self.create_subscription(Joy, '/joy', self.subscription_callback,10)
        #Creating a publisher which can be used anywhere in the class to publish data to a topic 
        self.publisher = self.create_publisher(Twist, '/cmd_vel', 1)
        #Creating a timer that will execute self.timer_callback ever 1 second.
        timer = self.create_timer(1, self.timer_callback)

    def subscription_callback(self,data):
        """A callback to execute when a message is received on the specified topic."""
        pass
    def timer_callback(self,data):
        """A callback to execute at a specified interval."""
        twistMsg = Twist() #Creating a message in python
        self.publisher.publish(twistMsg) # Publishing the message (Usually defined data as well)

def main(args=None):
    # Starting the node
    rclpy.init(args=args)
    node = ExampleNode()
    rclpy.spin(node)
    # Destroy the node explicitly if Node self-terminates
    minimal_publisher.destroy_node()
    rclpy.shutdown()
```
2. Define how the node is called in ROS2. A common way is to make it an executable after it is built.

Add a new line to console_scripts in `setup.py`.
```
... 
'console_scripts': [
            'executable_1 = path.to.file.file_name:main',
            'executable_2 = path.to.file2.file_name2:main',
        ],
...
```
Add any new dependencies to `package.xml`.
```
...
<exec_depend>python_package_dependency</exec_depend>
...
```

### Node in C++
1. Create a new C++ file and h++ file:
```
#include "rclcpp/rclcpp.hpp"

int main(int argc, char *argv[]) {
  rclcpp::init(argc, argv);
  auto node = rclcpp::Node::make_shared("ObiWan");

  RCLCPP_INFO(node->get_logger(),
              "Help me Obi-Wan Kenobi, you're my only hope");

  rclcpp::shutdown();
  return 0;
}
```

2. Add an executable definition for the node in Cmakelist.txt
```
add_executable(cpp_code src/ros2_cpp_code.cpp)
ament_target_dependencies(cpp_code rclcpp)

install(TARGETS
    cpp_code
    DESTINATION lib/${PROJECT_NAME}
)

3. Add new dependencies to `package.xml` similar to python definition
```

3. 

### Custom Messages
There are many predefined message types in ROS, which you should use whenever possible to prevent incompatibilities with other code. If necessary create a new message type with the following steps. 

- Before you start make sure you are in a package with a CMakLists.txt as messages are built with Cmake.
1. Create a message directory in your package. `mkdir msg`

2. Create a new message file. `touch MyMsg.msg`

3. Define structure of the message with other primitive types. For example:
```
int32 day
string month
int32 year
```
4. Add the following lines to package.xml
```
<buildtool_depend>rosidl_default_generators</buildtool_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<member_of_group>rosidl_interface_packages</member_of_group>
```
5. Add the following lines to CMakelists.txt
```
find_package(rosidl_default_generators REQUIRED)
...
set(msg_files
  "msg/AddressBook.msg"
)
...
rosidl_generate_interfaces(${PROJECT_NAME}
  ${msg_files}
)
...
ament_export_dependencies(rosidl_default_runtime)

```
A similar process can be used to define services.
## References

