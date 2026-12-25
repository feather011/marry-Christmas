<div align="center">

<h1>marry Christmas</h1>

一场藏在浏览器里的圣诞夜。戴上耳机，跟着白角鹿的铃声去找三颗星。

**[🎄 走进雪林 · Play in browser](https://feather011.github.io/marry-Christmas/)**　 · 　[下载离线版 · Download HTML](https://github.com/feather011/marry-Christmas/raw/refs/heads/main/index.html)

[![白角鹿站在圣诞树旁，极光下的雪橇飞过月亮](preview.jpg)](https://feather011.github.io/marry-Christmas/)

*Follow the stag through the snow, find three lost stars, and bring them back to the tree.*

</div>

## 从一串蹄印出发

靠近围着红围巾的白角鹿，按 **E** 摸摸它。沿着蹄印穿过雪林，留意红邮筒、冰面上的倒影，还有小木屋前的灯光。集齐三颗星，回到树前按 **E**。记得抬头。

<p align="center">
  <img src="gallery/lake.jpg" width="49%" alt="月光下的冰湖和雪花灯">
  <img src="gallery/cabin.jpg" width="49%" alt="壁炉旁的热可可、饼干和水晶球">
</p>

## 树下的礼物

面向圣诞树按 **E**，等枝头的雪簌簌落下。礼盒在雪地上弹两下，等它停稳后，再按 **E** 解开蝴蝶结。手机上轻触两次，分别摇树和拆礼物。

<p align="center">
  <img src="gallery/gift.jpg" width="78%" alt="白角鹿看着小熊从红色礼盒里弹出来">
</p>

小熊、雪人和小木马各带来一句祝福。要是遇到金色礼盒，记得在拆开后抬头看极光。

集齐三颗星后，先点亮圣诞树。等星雨结束，平视树干可以继续摇礼物，仰望树梢可以重看星雨。

## 木屋里的留声机

走到烛光旁的桌前，对准留声机按 **E** 或轻触，看唱针抬起，听下一首慢慢响起。在雪林里也能随时换曲。浏览器会记住你上次选的唱片。

<p align="center">
  <img src="gallery/gramophone.jpg" width="78%" alt="热可可和饼干旁的黄铜留声机">
</p>

第一次进入雪林，轻触画面就能听到《Last Christmas》的纯音乐版。来过的朋友可以按 **6**，或[直接听这张唱片](https://feather011.github.io/marry-Christmas/#last)。

| 按键 | 唱片 | 配乐 |
| --- | --- | --- |
| 1 | [雪林平安夜](https://feather011.github.io/marry-Christmas/#night) | 舒缓的钢琴与弦乐 |
| 2 | [驯鹿快车](https://feather011.github.io/marry-Christmas/#sleigh) | 雪橇铃与轻快的拨弦 |
| 3 | [炉边热可可](https://feather011.github.io/marry-Christmas/#cocoa) | 暖洋洋的摇摆爵士 |
| 4 | [极光来信](https://feather011.github.io/marry-Christmas/#frost) | 空灵的竖琴与弦乐 |
| 5 | [Jingle Bells · 铃儿响叮当](https://feather011.github.io/marry-Christmas/#jingle) | 铃铛与拨弦 |
| 6 | [Last Christmas](https://feather011.github.io/marry-Christmas/#last) | 默认曲，Wham! 录音的伴奏片段 |

## 操作

| 动作 | 键盘和鼠标 | 触屏 |
| --- | --- | --- |
| 行走与环视 | WASD 移动，鼠标环视 | 左侧滑动行走，右侧滑动环视 |
| 互动 | 对准目标按 E | 轻触目标附近 |
| 点亮提灯 | F | 长按右侧 |
| 寻找星光 | H | 附近没有交互目标时轻触 |
| 换唱片 | 1–6 选曲，N 下一首，Shift + N 上一首 | 在屏幕顶部左滑下一首，右滑上一首 |
| 切换声音 | M | 长按左侧 |

桌面上还可以按 **Shift** 奔跑、**空格** 跳跃、**P** 拍下没有界面提示的照片，按 **Esc** 释放鼠标。

第一次点击或轻触后，音乐和环境音才会响起。可以切换为仅音效，听踩雪声、鹿铃和壁炉里的木柴声。

## 离线运行与源码

下载 [`index.html`](index.html)，用支持 WebGL 2 的浏览器打开即可。刷新会重新开始。

- **画面** · Three.js r180。鹿的身体由连续曲面构成，蹄子按地面高度调整落点。松林使用实例化渲染，冰面会映出灯光和周围景物。
- **声音** · 《Jingle Bells》依据[1887 年《College Songs》第 70 页](https://archive.org/details/collegesongscoll00wait/page/70/mode/1up)收录的 James Pierpont 公版乐谱重新演奏。《Last Christmas》取自提供的 Wham! 录音，分离人声后剪辑成循环。其余四首原创器乐与环境音由 Sound 生成。音频均已内嵌。Web Audio 根据玩家的朝向、距离和木门开合调整声场。
- **源码** · 在 `index.html` 中搜索「下面是雪林的全部游戏逻辑」即可跳到场景代码。渲染库的 MIT 许可保留在文件内。
