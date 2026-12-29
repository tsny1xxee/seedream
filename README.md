# SEEDREAM 01 · 越过晨昏线

一段五秒的火箭跟拍镜头。七台发动机点亮尾部，镜头从侧后方移向箭体侧面，地球弧线逐渐落到画面下方。

**[下载整个项目 ZIP](https://github.com/tsny1xxee/seedream/archive/refs/heads/main.zip)** · [查看 1080p 短片](https://github.com/tsny1xxee/seedream/raw/refs/heads/main/Seedream.mp4) · [下载 Blender 模型](https://github.com/tsny1xxee/seedream/raw/refs/heads/main/Seedream.blend)

[![第 54 帧，火箭飞越地球晨昏线](Seedream%20%E9%A2%84%E8%A7%88%E5%9B%BE.jpg)](https://github.com/tsny1xxee/seedream/raw/refs/heads/main/Seedream-4K.png)

## 查看模型

1. 解压后用 Blender 4.5 LTS 或更新版本打开 `Seedream.blend`。地球背景已嵌入工程。
2. 按 **F12** 渲染当前帧。默认打开第 54 帧，和上方 4K 静帧的取景相同。
3. 按 **空格** 预览运镜。按 **小键盘 0** 退出相机视角，拖动鼠标中键环绕查看。单独看箭体时，可在大纲视图中隐藏 05 和 06 两组。

工程采用 Cycles。若显卡不支持 GPU 渲染，可在渲染属性里选择 CPU。分享版使用 OpenImageDenoise 降噪。

## 关于镜头

火箭、隔热瓦、喷管和翼面均为三维模型。尾焰采用分层网格和动态材质，远处的地球与云海采用 AI 生成的二维背景。相机环绕箭体，背景随镜头移动。合成的发动机声收录在 MP4 中。

| 文件 | 内容 |
| --- | --- |
| Seedream.blend | 可编辑的模型、材质、灯光和 120 帧动画 |
| Seedream-4K.png | 3840 × 2160 静帧 |
| Seedream.mp4 | 1920 × 1080，24 帧/秒，立体声 |
