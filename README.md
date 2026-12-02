# Dreamy Christmas Tree · 梦幻手势圣诞树

打开一封信 → 信纸化作光点汇聚成圣诞树。张开手散成星云（中心有一颗跳动的心），握拳聚回，捏合抓取照片放大。自带八音盒《Jingle Bells》（程序合成，公有领域旋律）。

在线体验：https://yyue5578-coder.github.io/dreamy-christmas-tree/?to=小美&from=阿明

## 自定义
- 链接参数：`?to=收信人&from=署名&msg=第一行|第二行|第三行`，`?skip=1` 跳过开场
- `letter.json`：`{"to":"…","from":"…","lines":["…"]}` 作为默认信件
- `music.mp3`：替换背景音乐
- `images/(1).jpg`、`(2).jpg`…：树上的照片（编号连续）

## 致谢
基于 [electronicminer/gesture-Christmas_tree-3d_with_photo](https://github.com/electronicminer/gesture-Christmas_tree-3d_with_photo)（MIT）修改。Three.js、MediaPipe 通过 CDN 加载。
