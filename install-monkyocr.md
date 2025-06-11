### 安装驱动
`
 sudo apt update
 
 sudo apt install nvidia-driver-535  # 535 

 下载anaconda 

 wget https://repo.anaconda.com/archive/Anaconda3-2024.06-1-Linux-x86_64.sh 

 conda create -n MonkeyOCR python=3.10 

 conda activate MonkeyOCR 

 git clone https://github.com/Yuliang-Liu/MonkeyOCR.git    //如果下载不了，可以本地下载 

 cd MonkeyOCR 

 # Install pytorch, see https://pytorch.org/get-started/previous-versions/ for your cuda version 

 pip install torch==2.5.1 torchvision==0.20.1 torchaudio==2.5.1 --index-url https://download.pytorch.org/whl/cu124    -i 
https://pypi.tuna.tsinghua.edu.cn/simple 

 pip install .   -i https://pypi.tuna.tsinghua.edu.cn/simple 

 ### 安装模型 
 pip install huggingface_hub  -i https://pypi.tuna.tsinghua.edu.cn/simple 

 python download_model.py 

 pip install modelscope   -i https://pypi.tuna.tsinghua.edu.cn/simple 

 python download_model.py -t modelscope 

  ### Gradio Demo页面
#### Prepare your env for gradio

pip install gradio==5.23.3 -i https://pypi.tuna.tsinghua.edu.cn/simple 

pip install pdf2image==1.17.0 -i https://pypi.tuna.tsinghua.edu.cn/simple 

sudo apt-get update

sudo apt-get install poppler-utils #依赖poppler

`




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

删除 404/无效的 channel
全部换成清华或中科大等完善的国内镜像，尤其是 main/free/r/msys2/cloud
不要有 repo.anaconda.com 和 anaconda/cloud/pytorch 这种不存在的路径
清理缓存再试
如还有问题，把 conda config --show channels 的输出发出来

(base) ubuntu@10-60-51-1:~$ conda config --show channels
channels:
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/bioconda/
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/pytorch/
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge/
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/msys2/
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/r/
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
  - defaults
 如何删除defaults
你可以用以下命令删除 conda 配置中的 defaults 源：

bash
conda config --remove channels defaults
