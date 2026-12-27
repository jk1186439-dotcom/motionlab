# MotionLab 测试报告（2026-12-27 v2）
## 已验证
- JS语法：node --check 通过
- 本地HTTP服务：curl 200，页面约152KB
- 效果计数：120（文字18/按钮18/卡片18/背景16/导航13/转场13/加载12/3D 12），无重复id；Node假DOM逐个渲染120个效果+生成源码/提示词，0失败
- GitHub条目：123（原57 + 新增66，gh api核实star/许可证/更新时间；10个候选404/重定向重复已剔除未虚构）
- 设计工具25、模板32（14个带动态预览）、UI组件28类、App案例10、小程序案例10、功能5大类
- 全网资源索引：候选118条curl -L批量验证，107条可达收录，11条403/401/451/超时剔除（清单见 docs/全网资源来源.md）
- 编辑器撤销/重做：参数修改入历史栈（同参数500ms内合并、上限60步），按钮+Ctrl+Z/Shift+Z/Y，恢复默认也可撤销
- 代码审查：编辑器参数->renderFx实时重渲染，源码/提示词由同一P参数生成；收藏/项目/配置localStorage持久化；组合器增删排序/导出；后台密码门+上下架存localStorage；搜索匹配站内动效+外部索引
## 手机适配（代码审查+断点核对，未真机实测）
- viewport：width=device-width, initial-scale=1, viewport-fit=cover
- 断点：≤900px 顶部导航横向滑动、侧边栏隐藏、分类chips横向滑动、编辑器纵向排列（预览上/参数下）、底部导航固定+env(safe-area-inset-bottom)、内容底部留白；≤560px 卡片单列、预览区150px、标题缩小（覆盖360/375/390/430宽度）
- 无横向滚动：html/body overflow-x:hidden，pre/画布 max-width:100%，源码区横向滚动
- 触摸：按钮/输入/滑杆/色板触摸目标≥44px；hover类效果（磁吸/倾斜/聚光灯/视差等）通过pointermove获得触摸等价操作；拖拽/左滑/下拉刷新用pointer事件
- 性能：卡片可见才播放、离屏暂停（IntersectionObserver）；画布按 min(devicePixelRatio,2) 缩放；prefers-reduced-motion 时定时动画只渲染一帧且CSS动画降级
- 深/浅色均有对应背景/文字色（代码审查对比度，未仪器测量）
## 网页模拟（非原生验证）
- App/小程序案例为网页交互模拟；小程序提供WXML/WXSS/JS/JSON示例，未在微信开发者工具实测
- 3D为Canvas手写（粒子球/星空/波浪/轮播/线框地球/立方体/双螺旋/圆环/金字塔/甜甜圈/行星/层叠），非Three.js
## 未验证/限制
- 无头浏览器被环境策略拦截（Chromium启动报WebGL domain policy），未做真实浏览器渲染/移动视口截图/手机真机触摸实测；手机适配为断点代码审查结论
- 管理后台为本地版（localStorage），无服务端权限/统计；资源数据库为前端数据结构
- ZIP导出为单文件示例下载，非整包示例工程
- GitHub数据为核实日快照，非实时API刷新；外部索引链接可能随时间失效

## MotionLab 2.0 测试（2026-12-27）
- Node假DOM全量：213动效逐个渲染 0失败；213个导出HTML逐个语法检查+含renderFx与效果id 0失败。
- 重点导出独立运行（假DOM执行导出script）：sphere粒子球/aurora极光/liquidnav液态玻璃导航/shared共享元素/galaxy星系/voiceorb语音球 均运行ok（约86KB自包含）。
- 搜索：星空粒子 top为 stars/plink/sphere/star3d（点赞粒子like降至第5）；液态玻璃导航 top1=liquidnav。
- 组合器HTML导出、ZIP打包（208字节测试包）、首页粒子核心、编辑器、实验室/GitHub/我的空间/工具/组合/效果/组件视图渲染均ok。
- 本地HTTP curl 200（252KB）。
- 未测：真实浏览器/手机真机/录屏（环境限制）；宽度320-1920为断点代码审查（≤430/≤900/桌面三档），非截图验证。

## MotionLab 2.1 测试（2026-12-27）
- 动效总数303（213+90），id与名称均303个无重复；分类：文字35/按钮34/卡片34/背景16/导航19/转场27/加载18/3D 16/宇宙22/科技23/流体22/AI 19/移动端18。
- Node假DOM全量：303动效逐个渲染0失败；303个导出HTML逐个语法检查+含renderFx与效果id 0失败。
- 新增效果导出独立执行抽查12个（pulsar/flame/attention/textcircle/btncharge/cardcompare/navpill/mobilerating/mobius/transpixel/loadbattery/agentsteps）均运行ok。
- 搜索「星空粒子」top4仍为stars/plink/sphere/star3d，点赞粒子第5。
- 未测：真实浏览器/手机真机（环境限制），为假DOM+断点代码审查结论。

## 2.1 精修测试（2026-12-27，jsdom 真实 DOM 运行）
- 5 个 script 语法检查全过；jsdom 加载整站 0 控制台错误。
- 动效库：13 分组连续浏览、303 卡、侧栏 14 项、手机横栏 14 项、303 个「应用到本站」按钮；gotoSec 定位成功；setActiveSec 高亮同步。
- 工具箱：13 分类组、47 工具卡、侧栏为工具目录（非动效分类）；渐变/玻璃/阴影/贝塞尔生成代码抽查正确；无统一「参数」滑块；参数名含单位。
- 组件库 13 组；GitHub 10 组（11 项目录，完整项目组含全部 123）。
- 应用到本站（极光背景类切换）、黑金主题变量、恢复默认、外观实验面板 7 主题、Ctrl+K 自然语言匹配、查看本站效果模式、编辑器应用按钮、代码工具栏均验证。
- 搜索「星空粒子」前四：星空背景/粒子连线/3D粒子球/3D星空。
- 未测：真实浏览器滚动手感、手机真机触摸、截图/录屏（环境无真实浏览器）；滚动联动以 IntersectionObserver 实现+jsdom 逻辑验证，未声称真机测过。
