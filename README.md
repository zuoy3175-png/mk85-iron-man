# MK85 · Iron Man Armor

一个使用 Blender 制作的 MK85 钢铁侠装甲个人建模与材质呈现项目。

## 在线预览

启用 GitHub Pages 后，打开仓库 Pages 地址即可查看作品集，并拖动旋转网页中的 3D 模型。

## 内容

- `index.html`、`style.css`：作品集页面
- `assets/mk85.glb`：网页交互预览模型（约 23 MB）
- `assets/*.png`：Blender 实际渲染的作品视图
- `MK85_Final_Presentation.blend`：Blender 最终工程文件

3D 模型由最终展示工程导出并通过 Meshopt 压缩；渲染图为 Blender 输出。

## GitHub Pages 部署

1. 在 GitHub 新建一个空仓库，例如 `mk85-iron-man`。
2. 将本文件夹内的内容推送到仓库 `main` 分支根目录。
3. 打开仓库 **Settings → Pages**，选择 **Deploy from a branch**、`main` 和 `/(root)`，保存。
4. 等待 GitHub Pages 构建完成，访问显示的 Pages 地址。

也可以用本机预览：在本文件夹运行 `python3 -m http.server 8000`，然后打开 `http://localhost:8000`。

## 许可与权利说明

本仓库中的原创建模工程与页面源码采用 MIT License。钢铁侠、MK85 角色设定及相关商标、影视形象和其他受保护元素属于其各自权利人。本项目为非官方、非商业个人作品集展示，不代表相关权利人背书。公开分享前，请确认你拥有公开发布模型、渲染图及相关素材的权利；本项目不授予钢铁侠相关知识产权的使用许可。
