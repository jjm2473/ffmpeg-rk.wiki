Welcome to the ffmpeg-rk wiki!

本项目是支持 Rockchip SoC 的 FFmpeg 版本，支持 [MPP](https://opensource.rock-chips.com/wiki_Mpp) 硬件编解码，支持 RGA 硬件缩放。

尝试之前先确保自己安装的固件或内核已经开启了 MPP ，RGA 以及 DRM 支持，如果支持，系统里面一般会有 `/proc/mpp_service`，`/dev/rga`，`/dev/dri` 或 `/dev/dma_heap` 等文件。

目前 RK3568 系列的 iStoreOS 固件已经支持上述特性。可以从这里下载体验 https://fw.koolcenter.com/iStoreOS/

ffmpeg-rk：

[编译/构建](https://github.com/jjm2473/ffmpeg-rk/wiki/%E7%BC%96%E8%AF%91)

[编解码](https://github.com/jjm2473/ffmpeg-rk/wiki/%E7%BC%96%E8%A7%A3%E7%A0%81)

[RGA滤镜](https://github.com/jjm2473/ffmpeg-rk/wiki/RGA%E6%BB%A4%E9%95%9C)

PS：
如果要集成到 Jellyfin ，这里已经有我构建好的 Docker 镜像：https://hub.docker.com/repository/docker/jjm2473/jellyfin-mpp 
如果使用 iStoreOS 固件，可以直接在后台的应用商店 iStore 安装 Jellyfin 体验。

