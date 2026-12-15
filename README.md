# Carlton · 卡尔顿

一只披风下的小幽灵，两副面孔。

**Carlton Snow** — 白披风 · 微笑  
**Carlton Smirk** — 坏笑 · 小舌尖

两只披风小幽灵的 3D 模型合集：Blender 源文件、GLB 模型，以及 360° 环视 + 旋转跳跃动画的展示视频。

![Carlton Snow & Carlton Smirk](showcase/Carlton_Showcase_NoText_Cover.jpg)

## 🎬 展示视频（无文字版）

**[showcase/Carlton_Showcase_NoText_1080p30.mp4](showcase/Carlton_Showcase_NoText_1080p30.mp4)** — 1920 × 1080 · 30 fps · 36.0 s · H.264 + AAC

纯展示：无标题、无字幕、无界面元素、无台标。只有模型、柔和的影棚背景、星光与原创配乐。

| 时间 | 内容 |
|---|---|
| 00:00 | SNOW 静态模型 · 360° 环视 |
| 00:07 | SMIRK 静态模型 · 360° 环视 |
| 00:14 | SNOW 动画 · 旋转跳跃 |
| 00:22 | SMIRK 动画 · 旋转跳跃 |
| 00:29 | 双形态同台 · 同步跳舞 |

封面：[showcase/Carlton_Showcase_NoText_Cover.jpg](showcase/Carlton_Showcase_NoText_Cover.jpg)。B 站投稿文案见 [showcase/bilibili_post.md](showcase/bilibili_post.md)。配乐为程序原创合成，无版权素材。

<details>
<summary>之前带标题与说明的版本（45.6 s）</summary>

**[showcase/Carlton_Showcase_1080p30.mp4](showcase/Carlton_Showcase_1080p30.mp4)** — 1920 × 1080 · 30 fps · 45.6 s · H.264 + AAC  
封面与分镜：[showcase/Carlton_Showcase_Cover.jpg](showcase/Carlton_Showcase_Cover.jpg) / [showcase/Carlton_Showcase_Storyboard.jpg](showcase/Carlton_Showcase_Storyboard.jpg)

</details>

## 📁 仓库内容

- **models/** — 静态模型：.blend 源文件 + .glb（glTF 2.0）
- **animations/** — 带「旋转跳跃」动作的 .blend，以及 .mp4 / .gif 预览
- **previews/** — 高清静态预览图（正面、斜侧、底部、面部特写）
- **showcase/** — 无文字展示成片与封面、带文字旧版、分镜图与 B 站投稿文案

## 🧬 模型信息

| 模型 | 造型 | GLB 三角面 | 材质数 | 静态 GLB 大小 |
|---|---|---:|---:|---:|
| Carlton Snow | 白披风 · 微笑 · 黑半球和双腿 | 156,392 | 9 | 2.9 MB |
| Carlton Smirk | 白披风 · 坏笑 · 小舌尖 | 222,812 | 14 | 4.1 MB |

- 制作版本：**Blender 5.2.5 LTS**
- models/*.glb：glTF 2.0 二进制（Y-up，含材质）。**GLB 是静态模型，不含动画。**
- models/*.blend：静态造型源文件，含材质、灯光与多个相机。
- animations/Carlton_*_Spin.blend：含完整 **「旋转跳跃」** 动作。36 帧 @ 25 fps，1.44 s 为一个无缝循环；包含旋转、跳跃、摆脚、眨眼与光芒效果。
- animations/Carlton_*_Spin.mp4 / .gif：该动画的循环预览。

## 🖥️ 查看方式

- **GLB**：在 Blender 5.2+ 中 *File → Import → glTF 2.0*，或拖到任意 glTF 查看器里查看静态模型。
- **Blender 源文件**：建议使用 Blender 5.2.5 LTS 打开；.blend 使用程序化材质与 Cycles 设置。
- **动画**：打开 animations/Carlton_*_Spin.blend，在时间线上播放 **第 1–36 帧（25 fps）** 即可查看旋转跳跃循环。
- **360° 环视**：直接看上面的展示视频。主角在转台镜头里完整转了 0° → 360°，随后播放动画。

## ✍️ 说明

- 模型、预览图、展示视频与配乐均为原创制作。
- 仓库目前未附开源许可证。欢迎查看、分享并链接到本仓库；如需商用或二次分发，请先联系作者。
