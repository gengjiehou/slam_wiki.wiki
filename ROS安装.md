# 🇨🇳 Ubuntu 20.04 使用清华镜像安装 ROS Noetic 全流程

适用于：**Ubuntu 20.04 (focal)**  
说明：完全基于国内镜像源（清华/中科大），无需翻墙。

---

## ✅ 1. 检查系统版本
```
lsb_release -a

输出为
Distributor ID: Ubuntu
Description:    Ubuntu 20.04.6 LTS
Release:        20.04
Codename:       focal
```
## ✅ 2. 删除旧的 ROS 源配置
```
sudo rm -f /etc/apt/sources.list.d/ros-latest.list
```

## ✅ 3. 添加清华 ROS 镜像源
```
sudo sh -c 'echo "deb https://mirrors.tuna.tsinghua.edu.cn/ros/ubuntu focal main" > /etc/apt/sources.list.d/ros-latest.list'
```
## ✅ 4. 添加清华 ROS 镜像源
```
方式 1：使用传统 apt-key（简单）
sudo apt install curl -y
curl -sSL https://mirrors.tuna.tsinghua.edu.cn/rosdistro/ros.key | sudo apt-key add -

```
## ✅ 5. 更新软件包索引
```
sudo apt update

若看到如下输出表示成功连接镜像源：
Hit:1 https://mirrors.tuna.tsinghua.edu.cn/ros/ubuntu focal InRelease
```
## ✅ 6. 安装 ROS Noetic 完整桌面版
```
sudo apt install ros-noetic-desktop-full -y
```
## ✅ 7. 配置环境变量
```
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
## ✅ 8. 验证安装
```
roscore
输出如下内容代表安装成功 🎉：
... logging to /home/yourname/.ros/log/...
started core service [/rosout]

再打开新的终端执行命令
rosrun turtlesim turtlesim_node

看到如下小乌龟的界面
```
<img width="499" height="541" alt="image" src="https://github.com/user-attachments/assets/c10b592e-6ee6-4d31-80c5-a08279eff71d" />


