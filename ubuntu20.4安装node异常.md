Docker 仓库问题：Ubuntu 20.04 已过支持期，Docker 不再维护其仓库，将源切换到 jammy（Ubuntu 22.04）可以解决此问题
NVM 优势：提供更灵活的 Node.js 版本管理，无需 root 权限，适合多版本开发环境



(mineru) ubuntu@VM-0-7-ubuntu:~/project/mineru/MinerU-master$ wget -qO- https://deb.nodesource.com/setup_20.x | sudo -E bash -
2025-06-11 13:30:43 - Installing pre-requisites
Hit:1 http://mirrors.tencentyun.com/ubuntu focal InRelease
Hit:2 http://mirrors.tencentyun.com/ubuntu focal-security InRelease
Ign:3 https://download.docker.com/linux/ubuntu jammy InRelease
Hit:4 http://mirrors.tencentyun.com/ubuntu focal-updates InRelease
Err:5 https://download.docker.com/linux/ubuntu jammy Release
  Could not handshake: Error in the pull function. [IP: 18.172.31.22 443]
Hit:6 https://nvidia.github.io/libnvidia-container/stable/deb/amd64  InRelease
Get:7 https://nvidia.github.io/libnvidia-container/stable/ubuntu18.04/amd64  InRelease [1,484 B]
Reading package lists... Done
E: The repository 'https://download.docker.com/linux/ubuntu jammy Release' no longer has a Release file.
N: Updating from such a repository can't be done securely, and is therefore disabled by default.
N: See apt-secure(8) manpage for repository creation and user configuration details.
2025-06-11 13:30:46 - Error: Failed to run 'apt-get update' (Exit Code: 0)




或者使用 NVM（Node Version Manager）安装 Node.js：

bash
# 安装 NVM
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash

# 使 NVM 生效
source ~/.bashrc

# 安装最新的 LTS 版本 Node.js
nvm install --lts

# 验证安装
node -v