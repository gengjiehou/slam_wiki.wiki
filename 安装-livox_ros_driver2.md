## 1.创建项目目录
```
mkdir -p ~/ros-project/ros2_ws/src
```

## 2.解压 livox_ros_driver2.zip 到 src 目录
```
unzip -o livox_ros_driver2.zip -d ~/ros-project/ros2_ws/src
```

## 3.生成配置文件
```
cp ~/ros-project/ros2_ws/src/livox_ros_driver2/package_ROS2.xml ~/ros-project/ros2_ws/src/livox_ros_driver2/package.xml
```

## 4.workspace 路径
```
cd ~/nz-ros-project/ros2_ws
```

## 5.构建 workspace
```
source /opt/ros/noetic/setup.sh
./build.sh ROS1
```

## 6.source 安装文件
```
source devel/setup.bash
```

## 7.写入 ~/.bashrc，避免重复
```
echo "source  ~/ros-project/ros2_ws/devel/setup.bash" >> ~/.bashrc
```

## 8.修改配置文件
```
进入配置文件目录
cd ~/ros-project/ros_ws/src/livox_ros_driver2/config 

vim MID360_config
``` 
<img width="664" height="741" alt="image" src="https://github.com/user-attachments/assets/a49a627a-71f7-495a-a741-13819cf1430c" />

## 9.测试
```
roslaunch livox_ros_driver2 rviz_MID360.launch
```
<img width="1621" height="760" alt="image" src="https://github.com/user-attachments/assets/ddd3f532-ed7f-4608-8c4d-90d8aadc1cab" />

