# UI Framework Next 机器人 · 拟物立体卡通

来源：UI Framework Next 项目 AI 对话组件的指定角色素材。仅设计参考，不包含业务代码。

<img src="ai-robot.png" width="220" alt="机器人原图">

| 主体底图 | 手臂/放大镜 | 眼睛 | 眯眼 | 嘴 |
|---|---|---|---|---|
| <img src="ai-robot-body.png" width="100"> | <img src="ai-robot-arm.png" width="100"> | <img src="ai-robot-eye.png" width="40"> | <img src="ai-robot-wink.png" width="40"> | <img src="ai-robot-mouth.png" width="40"> |

原始角色和主体为 252 × 256 PNG，四个面部元素只有眼、眯眼、嘴三类文件，左右眼复用同一形状并通过比例产生透视。手臂与主体使用同一透明画布以保持准确锚点。

首次 1.6 秒抬镜打招呼（手臂以 37% / 69% 为旋转中心，44–60% 到达峰值）；6 秒脸部表情循环，40% 处眨眼，89–94% 处右眼眯起、嘴部微笑放大；其余时间身体保持静止。面屏外像素维持原角色不改变，避免重新生成外壳或透明边缘。

使用 `transform` / `opacity`，CSS 连续插值，无逐帧 JS 定时器和整图硬切。IntersectionObserver + visibilitychange 控制暂停；所有层加载完成才切到动画，加载失败或 reduced motion 回退原图。

## 动画预览

<img src="preview.gif" width="220" alt="机器人表情和抬臂预览">

此 GIF 为依据原图层、旋转锚点和时间节点制作的 20fps 参考演示；原应用 CSS 由浏览器连续插值，不是该 GIF 的实现。

公开副本已去除 ai-robot.png 的附带元数据，RGBA 像素保持一致。
