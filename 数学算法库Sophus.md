## 1.下载Sophus算法包
```
windows
git clone https://github.com/strasdat/Sophus.git
然后上传到linux上
sudo chown -R jerry:jerry Sophus
sudo chmod -R 775 Sophus
```
## 2.修改文件
```
/Sophus/sophus目录下so2.cpp文件
修改文件：
SO2::SO2()
{
  unit_complex_.real() = 1.;
  unit_complex_.imag() = 0.;
}
修改为
SO2::SO2()
{
  unit_complex_.real(1.);
  unit_complex_.imag(0.);
}
```

## 3.编译
```
git checkout a621ff
如果报错
放弃当前修改
git reset --hard
然后再执行
git checkout a621ff

mkdir build && cd build && cmake ..
make
sudo make install
```

<img width="783" height="374" alt="image" src="https://github.com/user-attachments/assets/b03baca6-a3fd-4fd5-a7f6-4325e466a1bc" />
修改后
<img width="705" height="379" alt="image" src="https://github.com/user-attachments/assets/28f0bf58-68e2-4519-a9f0-b939c093d13e" />

修改
<img width="1610" height="411" alt="image" src="https://github.com/user-attachments/assets/51ccf0cf-6e49-4d77-9436-f65813cf4345" />
CV_RANSAC  修改为 cv::RANSAC
CV_WINDOW_AUTOSIZE  修改为 cv::WINDOW_AUTOSIZE
CV_INTER_LINEAR 修改为 cv::WINDOW_AUTOSIZE
