# Las Doce Uvas · 十二颗幸运葡萄

[打开跨年网页](https://bubbbbblehu-cell.github.io/doce-uvas/)

在手机上写下愿望，选择本地或马德里时间。点击「试播十二响」可提前体验，默认随试播开启配乐，可手动静音。钟面从 1 点顺时针走到 12 点，指针、数字和钟声共用三秒节拍。跨年时请保持页面在前台，想听钟声可提前打开右上角声音开关。零点起每三秒一响，共十二响。

愿望仅保存在当前浏览器的本地存储中，不会上传。切换浏览器或网址后，愿望不会随之迁移。

## 本地预览

在仓库目录执行 `python3 -m http.server 8127`，访问 http://localhost:8127/ 。网页使用原生 Canvas 和 Web Audio，无需构建。

GitHub Pages 从 main 分支根目录发布。

背景音乐 midnight.mp3 由 Sound 生成，时长 42 秒，从倒计时最后三秒开始播放。钟声由 Web Audio 单独调度。
