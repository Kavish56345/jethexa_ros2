cmake_minimum_required(VERSION 3.5)
project(jethexa_description)

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(robot_state_publisher REQUIRED)
find_package(gazebo_ros REQUIRED)
find_package(xacro REQUIRED)

## System dependencies are found with CMake's conventions
install(DIRECTORY urdf meshes rviz gazebo
  DESTINATION share/${PROJECT_NAME}
)

install(DIRECTORY launch
  DESTINATION share/${PROJECT_NAME}
)


ament_package()
