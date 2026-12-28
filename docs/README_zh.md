<p align="center">
  <a href="https://code2city.pages.dev/"><img src="../assets/banner.webp" width="100%" alt="Code2City：用代码写成的真实城市，可以步行、骑车和开车游览"></a>
</p>

<p align="center">
  <a href="https://code2city.pages.dev/"><img src="../assets/b-play.png" height="40" alt="开始游戏"></a>
  <a href="CONTRIBUTING_zh.md"><img src="../assets/b-build.png" height="40" alt="参与共建"></a>
  <a href="https://github.com/UrbanSphereLab/Code2City/discussions"><img src="../assets/b-talk.png" height="40" alt="讨论区"></a>
  <a href="../README.md"><img src="../assets/b-lang_zh.png" height="40" alt="English"></a>
</p>

搭建一座逼真的三维城市，通常要投入大量人力，而且建成之后很难再改。

**Code2City 换了一种做法：把城市写成代码。** 编码智能体从开放地图数据出发，编写能够生成整片街区的程序。程序运行后，真实的街道、建筑和人流就出现在浏览器里，你可以走进去自由探索。据我们所知，这是首个由编码智能体构建可探索真实城市的完整系统。

## 从地图到城市

开放数据告诉我们街道、建筑和树木的位置。智能体在此基础上编写代码，补全街区的外观、细节和日常活动。完成之后，再由另一批智能体逐处检查，指出与真实街区不符的地方。

<p align="center"><img src="../assets/how.webp" width="100%" alt="香港一条街的三个阶段：开放数据画出的线条，代码搭出的模型，游戏里的城市"></p>

## 六座可以探索的城市

<p align="center">
  <a href="https://code2city.pages.dev/?city=london"><img src="../assets/city-london.webp" width="32.6%" alt="伦敦，布鲁姆斯伯里：砖房旁的红色双层巴士"></a>
  <a href="https://code2city.pages.dev/?city=hongkong"><img src="../assets/city-hongkong.webp" width="32.6%" alt="香港，油麻地：招牌伸到街道上空"></a>
  <a href="https://code2city.pages.dev/?city=tokyo"><img src="../assets/city-tokyo.webp" width="32.6%" alt="东京，浅草：五重塔和金黄的银杏"></a>
  <a href="https://code2city.pages.dev/?city=sydney"><img src="../assets/city-sydney.webp" width="32.6%" alt="悉尼，岩石区：海港大桥前的邮轮"></a>
  <a href="https://code2city.pages.dev/?city=singapore"><img src="../assets/city-singapore.webp" width="32.6%" alt="新加坡，直落亚逸：高楼下的店屋和庙宇屋顶"></a>
  <a href="https://code2city.pages.dev/?city=sanfrancisco"><img src="../assets/city-sanfrancisco.webp" width="32.6%" alt="旧金山，俄罗斯山：Hyde Street 上的缆车"></a>
</p>

这套方法并不局限于这六座城市。只要有足够的开放数据，就可以继续扩展，地图上的圆环标出了一些有潜力的城市。如果你有想看到的街区，[欢迎告诉我们](https://github.com/UrbanSphereLab/Code2City/issues/new?template=new-city.yml)。

<p align="center"><a href="https://github.com/UrbanSphereLab/Code2City/issues/new?template=new-city.yml"><img src="../assets/world.webp" width="100%" alt="世界地图：伦敦、香港、东京、悉尼、新加坡和旧金山已在游戏中；圆环标出以后可以加入的地方，从蒙特利尔到开普敦"></a></p>

## 步行、骑行、滑板、驾车

<p align="center">
  <a href="https://code2city.pages.dev/?city=tokyo"><img src="../assets/walk.webp" width="49.2%" alt="步行穿过东京仲见世的摊铺"></a>
  <a href="https://code2city.pages.dev/?city=sydney"><img src="../assets/cycle.webp" width="49.2%" alt="骑车穿过悉尼岩石区"></a>
  <a href="https://code2city.pages.dev/?city=london"><img src="../assets/skate.webp" width="49.2%" alt="在伦敦 Bedford Place 踩滑板"></a>
  <a href="https://code2city.pages.dev/?city=hongkong"><img src="../assets/drive.webp" width="49.2%" alt="在香港弥敦道开的士"></a>
</p>

街上车流不息，行人会为你让路。你可以走进博物馆、酒馆和旧书店，在榕树下解一盘象棋残局，也可以跳上一辆缆车。游戏在电脑浏览器中直接运行，支持中英文，无需安装。

## 一句话，就能改变城市

城市由代码写成，修改起来也就像提一个要求那样简单。只要说一句“这里没有水果市场”，智能体就会改写相关代码，在街区里加上水果市场，其他地方不受影响。

<p align="center"><img src="../assets/edit.webp" width="100%" alt="两处修改前后的对比。香港，“这里没有水果市场”：一面普通的墙变成了一排水果摊。旧金山，“应该能坐上缆车”：玩家站上了缆车的踏板"></p>

## AI 智能体的城市考场

智能体看到的画面与人类玩家相同，使用的也是同样的键盘和鼠标。任务都来自日常生活：问路后找到车站，为火锅买齐食材，把蛋糕平稳地送到寿宴上。要完成这些任务，智能体需要看懂招牌、辨认方向、与人交谈、记住线索，并合理规划。

不同城市的文字、习惯和交通规则也各不相同，因此同样的任务还能检验，智能体在一座城市学到的能力，换一座城市是否依然有效。

## 参与共建

Code2City 的每座城市、每个场景和每种玩法都相对独立，可以不断增加。你可以推荐一片熟悉的街区，设计一种新玩法，哪怕只是指出一处错误，也很有帮助。不会写代码也没关系。

<p align="center">
  <a href="https://github.com/UrbanSphereLab/Code2City/issues/new?template=new-city.yml"><img src="../assets/add-city.webp" width="32.6%" alt="提议一座新城市"></a>
  <a href="https://github.com/UrbanSphereLab/Code2City/issues/new?template=gameplay.yml"><img src="../assets/add-play.webp" width="32.6%" alt="提议一种新玩法"></a>
  <a href="https://github.com/UrbanSphereLab/Code2City/issues/new?template=city-task.yml"><img src="../assets/add-task.webp" width="32.6%" alt="提议一个城市任务"></a>
  <a href="https://github.com/UrbanSphereLab/Code2City/issues/new?template=scene.yml"><img src="../assets/add-scene.webp" width="32.6%" alt="提议一处场景"></a>
  <a href="https://github.com/UrbanSphereLab/Code2City/issues/new?template=extended-version.yml"><img src="../assets/add-version.webp" width="32.6%" alt="说说你自己的版本"></a>
  <a href="https://github.com/UrbanSphereLab/Code2City/issues/new?template=problem.yml"><img src="../assets/add-fix.webp" width="32.6%" alt="反馈需要改正的地方"></a>
</p>

点击图片即可提交想法：[新城市](https://github.com/UrbanSphereLab/Code2City/issues/new?template=new-city.yml) · [新玩法](https://github.com/UrbanSphereLab/Code2City/issues/new?template=gameplay.yml) · [城市任务](https://github.com/UrbanSphereLab/Code2City/issues/new?template=city-task.yml) · [场景与地点](https://github.com/UrbanSphereLab/Code2City/issues/new?template=scene.yml) · [自己的版本](https://github.com/UrbanSphereLab/Code2City/issues/new?template=extended-version.yml) · [问题反馈](https://github.com/UrbanSphereLab/Code2City/issues/new?template=problem.yml)。每一类需要准备什么、提交之后如何进行，可以看看[参与指南](CONTRIBUTING_zh.md)。

这个仓库用于收集想法和交流讨论，不包含游戏源代码。接下来，我们会和社区一起选出下一座城市，并逐步开放制作城市、任务和场景的工具与模板，更多计划见[路线图](ROADMAP_zh.md)。

## 社区

欢迎到[讨论区](https://github.com/UrbanSphereLab/Code2City/discussions)提问、分享截图，或者聊聊你的想法。如果遇到问题，或者已经有具体的建议，可以直接[提交 Issue](https://github.com/UrbanSphereLab/Code2City/issues/new/choose)。中英文均可。

<!-- WECHAT（有了二维码图片后显示）
<p>
  <img src="https://raw.githubusercontent.com/UrbanSphereLab/.github/main/community/wechat.png" width="200" alt="UrbanSphere 微信群二维码"><br>
  扫码加入微信群。二维码如已过期，请在讨论区留言，我们会及时更新。
</p>
-->
<!-- MAIL（有了联系邮箱后显示）
研究合作请写信到 **ADDRESS**。
-->

<p align="center"><sub>地图数据 © OpenStreetMap contributors 及六座城市的公共机构，详见<a href="CREDITS.md">来源与许可</a>。使用图片或文字前，请先与我们联系。</sub></p>

<!-- family -->
---

<p align="center">
  <a href="https://github.com/UrbanSphereLab"><img src="https://raw.githubusercontent.com/UrbanSphereLab/.github/main/brand/mark-small.svg" height="34" alt="UrbanSphere"></a><br>
  <b><a href="https://github.com/UrbanSphereLab">UrbanSphere</a></b><br>
  <sub><a href="https://github.com/UrbanSphereLab/Code2City/blob/main/docs/README_zh.md">Code2City</a> · <a href="https://github.com/UrbanGround/UrbanGround">UrbanGround</a> · <a href="https://github.com/UrbanSphereLab/UrbanDev/blob/main/docs/README_zh.md">UrbanDev</a> · <a href="https://github.com/UrbanSphereLab/UrbanOdyssey/blob/main/docs/README_zh.md">UrbanOdyssey</a> · <a href="https://github.com/UrbanSphereLab/UrbanBlender/blob/main/docs/README_zh.md">UrbanBlender</a> · <a href="https://github.com/UrbanSphereLab/UrbanSimulation/blob/main/docs/README_zh.md">UrbanSimulation</a> · <a href="https://github.com/UrbanSphereLab/Urban-Last-Exam/blob/main/docs/README_zh.md">Urban Last Exam</a></sub>
</p>
