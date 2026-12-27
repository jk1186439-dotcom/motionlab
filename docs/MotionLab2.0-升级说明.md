# MotionLab 2.0 未来科技动效实验室（2026-12-27）
备份：git tag `v1.1-backup`（已推送）+ 本地 MotionLab-v1.1-backup.zip，可回滚。
## 新增功能清单
- 源码真实性修复（最高优先）：导出HTML序列化站内真实渲染函数（renderFx/renderNew/renderDomFx+参数P），自包含无依赖，打开即跑同一效果；React/Vue为同运行时挂载方式并如实说明，小程序标注需真机验证。
- 首页粒子能量核心：900粒子（按性能缩放），8形态（球体/DNA/星系/轨道/波浪/立方体/无限/品牌M）插值变形，拖拽惯性、鼠标排斥、触摸、双击爆发、颜色/速度控制；多层背景、真实统计数字滚动、标题字符解密+渐变流光。
- 视觉系统：#03050C/#080D1B/#10192B/#3478FF/#00E5FF/#825CFF/#24FFBB/#F4F7FF/#93A4C4；深/浅/跟随系统、主题色、玻璃透明度、动态强度。
- 导航7项+开发资源下拉、悬浮玻璃、滚动收缩、阅读进度、Ctrl+K全局搜索；手机底部Dock五项+安全区，顶栏60px。
- 精选Bento大卡、卡片倾斜/工具条（收藏/组合/复制代码/AI指令/分享链接）。
- 编辑器三栏工作台：资源/画布/参数，参数按分类动态生成（弹簧/粒子/光照/透视等），设备预览（iPhone/Android/iPad/桌面/小程序/自定义+横竖屏，标注模拟）、时间轴、导入导出JSON、预设、随机、多版本对比。
- 组合器：多效果同画布图层（拖拽/排序/锁定/隐藏/复制/删除/位置尺寸旋转/混合/透明度/触发/延迟）、时间轴、11页面预设、导出HTML/React/Vue/JSON/Markdown/AI提示词/本地打包ZIP；小程序等平台导出标开发中。
- 动效 120→213（新增93：宇宙12/科技HUD14/流体12/AI视觉11/文字9/按钮8/卡片8/转场8/移动端12，含原分类扩充；未达300，如实记录，差87）。
- GitHub中心：20分类筛选、对比（最多4）、收藏、复制git clone安装命令、生成接入AI指令、商用/许可证说明；数据为2026-12-27 API核实快照，Fork未知如实标注。
- 设计工具 25→47（新增霓虹/粒子背景/网格/贝塞尔/SVG路径/配色/字体/响应式/设备尺寸/图片/二维码演示/正则/JSON/代码美化/沙箱运行器/性能实测/占位图/Favicon/动画时长/液态玻璃/高级渐变）。
- AI提示词：7工具×11项目类型×8模式，本地规则生成（非AI接口，不伪装），可填项目需求。
- 我的空间：收藏/历史/组合/提示词/主题/备份导入导出，本地存储，无云同步如实标注。
- 性能四档：极致/均衡/省电/简洁（粒子缩放），离屏暂停、页面隐藏暂停、DPR≤2、reduced-motion。
- 路由：#/view 与 #/fx/id 独立链接，兼容旧 #fx=id，pushState前进后退，返回首页清旧ID；搜索评分排序（星空粒子优先于点赞粒子）。
## 参考研究（2026-12-27实际访问，curl状态）
200：reactbits.dev、ui.aceternity.com、magicui.design、motion.dev、hover.dev、animista.net、framer.com、gsap.com、react-spring.dev、threejs.org、spline.design、awwwards.com、rive.app、lottiefiles.com；202：dribbble.com；403（机器人拦截，未抓取）：uiverse.io、shadertoy.com、tympanus.net/codrops、codepen.io。
GitHub核实：greensock/GSAP ★33149（许可证API未返回，商用需核实）、codemirror/dev ★7786 NOASSERTION、mermaid-js/mermaid ★91658 MIT、tsparticles/tsparticles ★9199 MIT；studio-freight/lenis 404（仓库已迁移，未收录虚构）。
原则：仅设计参考+原创实现，未抓付费资源，未引入大型框架（自写Canvas/CSS，单文件离线）。
## 已修复问题
源码与预览不一致、返回首页URL残留旧ID、刷新跳回详情、导航换行、手机顶栏占空间、卡片简介重复（按场景生成）、搜索相关性、组合器无直观预览、浏览器返回与状态不一致。
## 维护教程
改 index.html 后：node假DOM全量检查（渲染+导出）→ git commit（noreply邮箱）→ push main → curl验证Pages 200与新内容标记。新增效果：在2.0层NEWFX加条目并在renderNew/renderDomFx实现引擎，导出自动同源。
## 未完成/未测（如实）
动效未达300（213，差87）；录屏交付（首页/编辑器/组合/手机）环境无可用录屏/无头浏览器，未做，不用截图冒充；手机真机、移动视口截图未测（断点代码审查）；二维码工具为演示图案非可扫码；GitHub Fork/实时刷新未接入；云同步未接入。
