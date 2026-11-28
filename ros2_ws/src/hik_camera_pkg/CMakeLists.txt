cmake_minimum_required(VERSION 3.8)
project(hik_camera_pkg)
set(CMAKE_CXX_STANDARD 17)

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(cv_bridge REQUIRED)
find_package(OpenCV REQUIRED)

# ==================== 海康 SDK 路径 ====================
include_directories(/opt/MVS/include)
link_directories(/opt/MVS/lib/64)

# ==================== 迈德 SDK 路径 ====================
include_directories(/home/gyp/下载/linuxSDK_V2.1.0.50_20261109/include)
link_directories(/home/gyp/下载/linuxSDK_V2.1.0.50_20261109/lib/x64)

# ==================== 编译海康节点 ====================
add_executable(hik_camera_node src/hik_camera_node.cpp)
ament_target_dependencies(hik_camera_node rclcpp sensor_msgs cv_bridge OpenCV)
target_link_libraries(hik_camera_node MvCameraControl)

# ==================== 编译迈德节点 ====================
add_executable(mind_camera_node src/mind_camera_node.cpp)
ament_target_dependencies(mind_camera_node rclcpp sensor_msgs cv_bridge OpenCV)
target_link_libraries(mind_camera_node MVSDK)

# ==================== 安装节点 ====================
install(TARGETS
  hik_camera_node
  mind_camera_node
  DESTINATION lib/${PROJECT_NAME}
)

ament_package()
