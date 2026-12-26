# Doyo 白鸟 · 拟物立体卡通

来源：Doyo 项目中明确指定的原创角色资源；仅设计参考。没有复制项目应用源码。

<img src="daybird.png" width="220" alt="Doyo 原图">

- `plush.png`：主体、帽子、握笔翅膀、自由翅膀的四格透明图集。
- `details.png`：独立眼睛、鸟喙、便签、专注计时器的四格透明图集。
- `accents.png`：装饰图集（阴影、眼睑、笔迹、星星、声音条、彩纸等）。
- `motion.json`：512 × 512 舞台，60fps，20 个图集裁切矩形，8 套三秒动作，每套 180 帧。原始数据未改。

<img src="plush.png" width="250" alt="主体图集"> <img src="details.png" width="250" alt="细节图集"> <img src="accents.png" width="250" alt="装饰图集">

动作：`hello`（打招呼）、`listen`、`think`、`write`、`done`、`focus`、`rest`、`idle`。业务动作优先于待机；首页闲置 30 秒后休息，31.5 秒停在睡姿。静态图用于图标、侧栏和减少动态效果模式。

动作数据格式：`atlas` 为 `[sheet,x,y,width,height]`；每帧由后向前绘制 `[sprite,centerX,centerY,width,height,angle,alpha]`，坐标、尺寸为 0.1 舞台单位，角度为 0.1 度（顺时针），透明度 0–255。图集顺序 plush → details → accents。

设计关键：先固定角色体积、材质和同一方向光照，再拆肢体、帽子和面部；保留每个部件的透明边缘；画面中的笔尖与纸面应始终有合理的接触关系。

## 动画预览（实际动作数据，采样 20fps）

<img src="previews/hello.gif" width="128" alt="hello"> <img src="previews/listen.gif" width="128" alt="listen"> <img src="previews/think.gif" width="128" alt="think"> <img src="previews/write.gif" width="128" alt="write"> <img src="previews/done.gif" width="128" alt="done"> <img src="previews/focus.gif" width="128" alt="focus"> <img src="previews/rest.gif" width="128" alt="rest"> <img src="previews/idle.gif" width="128" alt="idle"> 
