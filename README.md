# ba-frontend-style · v3.3.2

面向现有网页、桌面程序和游戏工具的 Blue Archive 风格前端技能。保留业务、路由、数据和交互语义，只迁移视觉层。

- BA 配色、圆体、斜面与呼吸背景。
- 四色按钮、选择变体、设置侧栏、默认底部图标栏。
- 可调用的蓝紫启动幕、平板扫荡和 ba-click-fx 1.3.9。
- Web 可直接试用；Qt、WPF、Unity 等按原生技术栈迁移，不承诺复制脚本即可运行。

## 使用

将仓库目录放入你所用 Agent 的 skills 目录，以 [SKILL.md](SKILL.md) 作为入口。
浏览器示例须通过 HTTP 运行：在仓库目录运行 python -m http.server 8765，打开 http://127.0.0.1:8765/examples/demo.html。
另有 [组件变体](examples/variants-lab.html)、[转场和扫荡](examples/motion-lab.html)、[原版点击效果](examples/upstream-fx-lab.html)、[主标题生成](examples/logo-generator.html)。

## 公开版边界

这是 **v3.3.2 公开净版**，保留技能规范、交互和演示。参考程序中提取的图集、纹理、字体副本和音效未随包发布。受影响位置用新绘制几何或本机字体替代，视觉细节与本地研究版不完全相同。本仓库不包含游戏原片、游戏角色图、原始图集、视频制作工程或用户环境记录。详见 [PUBLIC-SCOPE.md](PUBLIC-SCOPE.md)。

本项目是同人研究工具，与游戏权利方或所列工具、平台的提供方没有官方合作关系。
