# A Christmas Reverie · 光影圣诞树

一个运行于手机与桌面浏览器的 3D 光影圣诞树。金色光点聚成树、散作星河，也可以把个人照片放进这片光影。

基于 [catwithtudou/christmas-tree](https://github.com/catwithtudou/christmas-tree) 继续改造，保留 Three.js、MediaPipe 和单文件静态部署方式。

## 在线体验

[打开光影圣诞树](https://xyc123qwe.github.io/christmas-tree/christmas_tree.html)

手机浏览器需要使用 HTTPS。摄像头仅在点击“开启手势”后申请；拒绝权限不会阻塞页面，也不会影响触控操作。

## 视觉与交互

- **金色光点树**：树心微光、中间色层与少量闪点构成体积，辅以暖色光雾和远景星尘。
- **三种画面**：聚拢成树、散开成星河、照片安全框聚焦。
- **电影海报式排版**：树下衬线标题、深色冷暖空气、克制的底部工具层。
- **移动优先**：根据屏幕宽高比、短屏和状态变化重新取景，支持安全区域。
- **手势控制**：握拳聚拢、张开手掌散开、捏合聚焦；包含连续帧确认和捏合释放检测。
- **完整触控后备**：拖动旋转、按钮切换形态、点击照片聚焦、点击空白退出。
- **本地照片**：多选上传、等比例压缩、横竖照片适配；文件不上传服务器。
- **辅助功能**：音乐开关、帮助面板、手势光标开关、高清截图、减少动态效果适配。

## 本地运行

无需安装依赖或执行构建。请通过 HTTP 服务器打开，不要直接双击 HTML：

```bash
python -m http.server 4173
```

访问：

```text
http://localhost:4173/christmas_tree.html
```

## GitHub Pages 部署

1. Fork 仓库。
2. 进入 **Settings → Pages**。
3. 选择 **Deploy from a branch**。
4. 选择 `main` 分支与 `/ (root)`，保存。
5. 部署完成后访问：

```text
https://<你的用户名>.github.io/christmas-tree/christmas_tree.html
```

仓库入口文件为 `christmas_tree.html`，不是 `index.html`。

## 隐私与资源管理

- 摄像头视频只用于本机手势识别，不录音、不录制、不上传。
- 上传照片只在当前浏览器内解码并显示，不写入仓库或服务器。
- 关闭手势时停止视频轨道并释放 MediaPipe 实例。
- 页面后台暂停渲染和识别，恢复时重建时间基准。
- 照片数量默认限制为 24 张，大图长边压缩至 1024px。

## 红队审核机制

项目采用设计、导演、画家视角的 **AI 模拟红队**，进行初审、复审和发布前代码审查。模拟角色不代表相关人物本人参与或背书。

审核记录、发布门槛及未验证项见 [RED_TEAM.md](./RED_TEAM.md)。

## 验证边界

已检查桌面与多种手机尺寸的树态、散开态和聚焦态，验证照片解码、聚焦退出、摄像头拒绝降级及关键状态回归。

**真实安卓设备上的手势准确率、持续帧率、温升、系统相册和后台恢复仍需真机验证。** 不使用“完美适配”或未经实测的“稳定 60fps”作为结论。

## 技术栈

- Three.js 0.160
- MediaPipe Tasks Vision 0.10.3
- 原生 HTML / CSS / JavaScript
- GitHub Pages

## 许可证

沿用原项目的 Apache License 2.0，详见 [LICENSE](./LICENSE)。
