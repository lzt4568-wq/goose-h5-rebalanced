# 测试一下你是陆军还是海军

阿祖玩AI原创的手机端职场梗测试。答完 10 道题，看看你是陆军、海军、海军陆战队、海岛奇兵，还是空军。

纯属整活，请勿对号入座。

## 效果预览

<img src="assets/cover.jpg" alt="陆军还是海军测试封面" width="360">

<img src="assets/army.jpg" alt="陆军结果：陆军也有自在生" width="200"> <img src="assets/navy.jpg" alt="海军结果：你说话有陆军口音" width="200"> <img src="assets/marine-v2.jpg" alt="海军陆战队结果：最陆军的海军" width="200">

<img src="assets/island-v2.jpg" alt="海岛奇兵结果：边缘中的边缘" width="200"> <img src="assets/air.jpg" alt="空军结果：没被裁就算赢" width="200">

[在小红书查看这条内容](https://xhslink.cn/o/40yl2oMKurt)

## 怎么玩

打开首页，点击「开始测试」。点选后自动进入下一题，可以返回修改。结果页会显示对应企鹅图，也可以重新鉴定。

末题选择「陆军」会直接得到陆军结果。选择「海军」或「不清楚」时，由前 9 题的答案决定。

## 本地预览

在仓库目录执行 `python3 -m http.server 8765`，然后打开 <http://localhost:8765>。页面由一个 HTML 文件和六张图片组成，样式、题目和计分逻辑都在 HTML 内，无需构建。

## 部署

- DevFile：把根目录的 `index.html` 和 `assets/` 一起打成 ZIP 上传，确保 `index.html` 位于 ZIP 根目录。
- GitHub Pages：进入仓库的 **Settings → Pages**，选择从分支部署，使用 `main` 分支的根目录。
- 页面使用相对图片路径，也可部署到其他静态托管平台。

封面人数通过第三方计数接口共享，不需要自建服务。复刻项目时请替换 HTML 里的计数键，避免与原项目共用计数。

## 制作方法

想做自己的测试 H5，可以下载 [quiz-h5-builder](https://github.com/lzt4568-wq/quiz-h5-builder)。它整理了从找热点、做分享结果卡到倒推题目和部署的流程。

## 关注阿祖玩AI

- [抖音个人主页](https://v.douyin.com/SJiU-yojgWg/)
- [小红书个人主页](https://xhslink.cn/o/7e5ChaFULbE)
