[ROS - The Robot Operating System](www.ros.org) is not an _operating system_ but a _middleware_ and set of libraries that facilitates the development and execution of distributed robotic systems.

ROS Provides some convenient classes / utilities:

* `ros::Time`
* `ros::Duration`
* `ros::Time::now()`

ROSMOD is built upon ROS, so you can use:

* `ros::Publisher`
* `ros::Subscriber`
* `ros::Client`
* `ros::Server`
* `ros::Timer`
* `ros::NodeHandle`

Additionally, ROSMOD adds (to each `Component`):

* `config`
* `logger`