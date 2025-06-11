1、安装NVIDIA
方法 1：使用 Ubuntu 软件源安装
添加官方 NVIDIA 驱动 PPA：

bash
sudo apt update
sudo apt install nvidia-driver-535  # 535是当前最新的稳定版本，可能需要根据你的显卡兼容性选择其他版本

2、安装conda
ubuntu@10-60-51-1:~/software$ wget https://repo.anaconda.com/archive/Anaconda3-2024.06-1-Linux-x86_64.sh
--2025-06-11 09:26:58--  https://repo.anaconda.com/archive/Anaconda3-2024.06-1-Linux-x86_64.sh
Resolving repo.anaconda.com (repo.anaconda.com)... 100.65.138.175
Connecting to repo.anaconda.com (repo.anaconda.com)|100.65.138.175|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1056829859 (1008M) [application/octet-stream]
Saving to: ‘Anaconda3-2024.06-1-Linux-x86_64.sh’

Anaconda3-2024.06-1-Linux-x86_64.sh                                 100%[=================================================================================================================================================================>]   1008M  2.69MB/s    in 5m 42s

2025-06-11 09:32:41 (2.95 MB/s) - ‘Anaconda3-2024.06-1-Linux-x86_64.sh’ saved [1056829859/1056829859]
