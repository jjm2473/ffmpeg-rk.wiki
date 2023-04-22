# CHS:

正常的编译就不多说了，依赖 Rockchip 的 MPP 和 RGA ，以及 libdrm, libx264。
* MPP: https://github.com/JeffyCN/rockchip_mirrors/tree/mpp
* RGA: https://github.com/JeffyCN/rockchip_mirrors/tree/linux-rga

如果是 OpenWRT 编译，不用浪费时间研究，直接使用这些代码:
* https://github.com/jjm2473/packages/tree/main/multimedia/ffmpeg-mpp
* https://github.com/jjm2473/packages/tree/main/multimedia/rkmpp
* https://github.com/jjm2473/packages/tree/main/multimedia/rkrga

如果打算使用 Docker 部署 Jellyfin，那也不需要自己编译，直接使用我编译好的镜像：
* https://hub.docker.com/r/jjm2473/jellyfin-mpp

------
# ENG:

This project depends on Rockchip's MPP and RGA, and libdrm, libx264.
* MPP: https://github.com/JeffyCN/rockchip_mirrors/tree/mpp
* RGA: https://github.com/JeffyCN/rockchip_mirrors/tree/linux-rga

If you are working with OpenWRT, don't waste your time on tuning compilation parameters, just use these Makefiles:
* https://github.com/jjm2473/packages/tree/main/multimedia/ffmpeg-mpp
* https://github.com/jjm2473/packages/tree/main/multimedia/rkmpp
* https://github.com/jjm2473/packages/tree/main/multimedia/rkrga

If you plan to use Docker to deploy Jellyfin, you don’t need to compile it yourself, just use the image I compiled:
* https://hub.docker.com/r/jjm2473/jellyfin-mpp

