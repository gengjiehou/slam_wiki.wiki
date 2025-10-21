## 1.创建项目目录
```
mkdir -p ~/ros-project
```

## 2.解压 Livox-SDK2.zip 到项目目录
```
unzip -o Livox-SDK2.zip -d ~/ros-project/
```

## 3.创建 build 目录
mkdir -p ~/ros-project/Livox-SDK2/build && cd  ~/ros-project/Livox-SDK2/build

## 4.使用 CMake 生成 Makefile
```
cmake ..
```

## 5.使用所有 CPU 核心编译
```
make
```

## 6.安装到系统路径
```
sudo make install
```