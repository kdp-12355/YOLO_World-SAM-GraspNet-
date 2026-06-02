# YOLO_World-SAM-Gra基于你从零到成功跑通整个项目的完整过程，以下是**YOLO-World + SAM + GraspNet 机械臂抓取仿真系统**的完整实现步骤总结：

---

## 一、环境准备

### 1.1 创建 Conda 虚拟环境
```bash
conda create -n yolo_sam_grasp python=3.9
conda activate yolo_sam_grasp
```

### 1.2 安装 PyTorch（CUDA 11.3 版本）
```bash
pip install torch==1.12.1+cu113 torchvision==0.13.1+cu113 torchaudio==0.12.1 --extra-index-url https://download.pytorch.org/whl/cu113
```

### 1.3 安装其他依赖
```bash
pip install spatialmath-python==1.1.14
pip install roboticstoolbox-python==1.1.1
pip install modern-robotics==1.1.1
pip install mujoco==3.3.1
pip install ultralytics==8.3.98
pip install git+https://github.com/openai/CLIP.git
```

---

## 二、项目源码获取

### 2.1 下载 manipulator_grasp 项目
```bash
git clone https://gitee.com/chaomingsanhua/manipulator_grasp.git
cd manipulator_grasp
```

### 2.2 下载 graspnet-baseline
```bash
git clone https://github.com/graspnet/graspnet-baseline.git
cd graspnet-baseline
```

### 2.3 修改 requirements.txt
- 指定 `numpy==1.23.4`
- 删除 `torch` 相关行（已手动安装）

```bash
pip install -r requirements.txt
```

### 2.4 编译自定义算子
```bash
# PointNet++ 算子
cd pointnet2
python setup.py install
cd ../

# k-NN 算子
cd knn
python setup.py install
cd ../
```

### 2.5 安装 graspnetAPI
```bash
git clone https://github.com/graspnet/graspnetAPI.git
cd graspnetAPI
# 修改 setup.py 中的 sklearn → scikit-learn
pip install .
cd ../
```

---

## 三、下载预训练权重

在 `manipulator_grasp` 文件夹中创建目录并放入权重：
```bash
mkdir -p logs/log_rs
# 将 checkpoint-rs.tar 放入 logs/log_rs/
```

---

## 四、Ubuntu 24.04 特定修复

### 4.1 安装 OpenGL 库（替代已废弃的包）
```bash
apt update
apt install -y libgl1 libglx-mesa0 libgl1-mesa-dev libglu1-mesa-dev freeglut3-dev mesa-utils libglfw3-dev
```

### 4.2 创建过渡包（解决依赖检查）
```bash
apt install -y equivs

cat > /tmp/libgl1-mesa-glx << 'EOF'
Section: misc
Priority: optional
Standards-Version: 3.9.2
Package: libgl1-mesa-glx
Version: 23.0.4-0ubuntu1
Maintainer: Dummy <dummy@localhost>
Description: Dummy transitional package for libgl1-mesa-glx on Ubuntu 24.04
EOF

cd /tmp && equivs-build libgl1-mesa-glx
dpkg -i libgl1-mesa-glx_23.0.4-0ubuntu1_all.deb
```

---

## 五、代码修复

### 5.1 修复 `torch._six` 缺失问题
编辑 `graspnet-baseline/dataset/graspnet_dataset.py`：
```python
# 原代码
from torch._six import container_abcs

# 修改为
import collections.abc as container_abcs
```

### 5.2 在 main_yoloWorld_sam.py 开头添加导入
```python
import spatialmath as sm
import modern_robotics as mr
```

---

## 六、运行系统

### 6.1 设置环境变量
```bash
export DISPLAY=:1
export MUJOCO_GL=egl  # 或 glfw / osmesa
export XDG_RUNTIME_DIR=/tmp/runtime-root
mkdir -p $XDG_RUNTIME_DIR
```

### 6.2 运行主程序
```bash
cd /workspace/YOLO_World-SAM-GraspNet/YOLO_World-SAM-GraspNet
conda activate yolo_sam_grasp
python main_yoloWorld_sam.py
```

### 6.3 交互操作
1. 在终端输入物体名称（如 `apple`、`banana`、`box`）
2. 如果是 `box` 等未自动检测到的物体，点击图像中的目标位置
3. 观察机械臂在 MuJoCo 仿真中执行抓取

---

## 七、常见问题解决

| 问题 | 解决方案 |
|------|----------|
| `libgl1-mesa-glx` 找不到 | Ubuntu 24.04 使用过渡包方案（见第四步） |
| `glxinfo: command not found` | `apt install mesa-utils` |
| `ModuleNotFoundError: No module named 'torch._six'` | 修改导入为 `collections.abc` |
| `GLX: Failed to make context current` | 使用 `xvfb-run -a python main_yoloWorld_sam.py` |
| CUDA 版本不匹配 | 在 conda 环境中安装匹配的 cudatoolkit |
| `cuda_runtime_api.h: No such file` | 使用系统完整版 CUDA Toolkit |

---

## 八、系统工作流程

```
用户输入文本提示 (如 "apple")
    ↓
YOLO-World 零样本检测 → 物体边界框
    ↓
SAM 图像分割 → 精确掩码
    ↓
RGB-D 相机 → 掩码区域点云
    ↓
GraspNet → 抓取姿态 + 置信度
    ↓
UR5 机械臂 → MuJoCo 仿真执行抓取
```

---

## 九、验证成功的标志

- ✅ `glxinfo` 正常输出 Mesa 版本
- ✅ 程序启动无 `AttributeError: 'NoneType' object has no attribute 'glGetError'`
- ✅ 输入物体名称后显示 `Auto-selected xxx with confidence X.XX`
- ✅ MuJoCo 窗口显示机械臂运动并抓取物体
- ✅ Open3D 警告可忽略，不影响功能

-<img width="1238" height="942" alt="image" src="https://github.com/user-attachments/assets/0fdfbb4d-dd32-4013-b49a-6ee5b135e10f" />


如果仿真窗口无法显示（仅限 VNC）
如果只看到终端输出但没有图形窗口，在 VNC 里手动指定显示编号再运行一次：

bash
export DISPLAY=:1
python main_yoloWorld_sam.py



如果还是没有窗口，可以尝试切换渲染后端：

bash
export MUJOCO_GL=glfw
export DISPLAY=:1
python main_yoloWorld_sam.py



这套方案已在 **Ubuntu 24.04 (Noble) + VNC + Docker 容器** 环境中完整验证通过。如需部署到其他环境（如真实机械臂、ROS 集成），可按此步骤调整。
