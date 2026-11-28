# 工业相机取流节点作业
## 1. 介绍
通过海康和迈德官方提供的SDK来实现对应相机的取流
## 2.前置
*   **运行环境**：Ubuntu22.04
*   **相机及型号**：海康MV-CA013-21UC；迈德
*   **依赖**：海康MVS SDK；迈德 SDK
*   **库**：Opencv
## 3.构建方式
在工作文件夹终端执行：
```
colcon build --packages-select hik_camera_pkg
source install/setup.bash
```
## 4.运行方式
### 4.1 海康
```
ros2 run hik_camera_pkg hik_camera_node
```
* **话题**：/camera/image_raw
* **消息类型**：sensor_msgs/msg/Image
### 4.2 迈德
```
ros2 run hik_camera_pkg mind_camera_node
```
* **话题**：/mind_camera/image_raw
 * **消息类型**：sensor_msgs/msg/Image
 >关闭时按**Ctrl + C**可以正常关闭取流并释放相机
## 5.其他参数
 * **QoS**：默认队列长度
 *  **发布格式**：全彩
## 6.问题以及解决方案
### 颜色格式错误
* **原因**：BRG格式错误
*  **解决**：调用CV_8UC3库转换色彩
## 7.注意事项
文件中未包含两款相机的SDK 使用时要先准备好并修改cpp文件中头文件的路径
