硬件转码成h264 (Hardware Transcode to h264)：
```
ffmpeg -i /usr/local/test.mp4 -vf 'scale_rga' -c:v h264_rkmpp -q:v 80 -f matroska -y test.mkv
```

硬件转码成h264，同时进行硬件缩放 (Hardware Transcode to h264, and scale down to 1280x720 using RGA)：
```
ffmpeg -i /usr/local/test.mp4 -vf 'scale_rga=w=1280:h=720' -c:v h264_rkmpp -q:v 80 -f matroska -y test.mkv
```
或者 (OR)
```
ffmpeg -i /usr/local/test.mp4 -vf 'scale_rga=1280x720' -c:v h264_rkmpp -q:v 80 -f matroska -y test.mkv
```

使用硬件解码，软件编码成h264  (Software Transcode to h264)：
```
ffmpeg -i /usr/local/test.mp4 -vf 'hwdownload,scale' -c:v libx264 -f matroska -y test.mkv
```

使用硬件解码，软件编码成png图片 (Transcode to png)：
```
ffmpeg -i /usr/local/test.mp4 -an -vframes 1 -vf 'hwdownload,scale' -c:v png -f image2 -y test.png
```

使用硬件解码并缩放，软件编码成png图片 (Transcode to png, and scale down to 1280x720 using RGA)：
```
ffmpeg -i /usr/local/test.mp4 -an -vframes 1 -vf 'scale_rga=1280x720,hwdownload,scale' -c:v png -f image2 -y test.png
```

软件解码，硬件编码（需要指定解码器，一般用不上）：
```
ffmpeg -c:v h264 -i /usr/local/test.mp4 -vf 'scale_rga' -c:v h264_rkmpp -q:v 80 -f matroska -y test.mkv
```
