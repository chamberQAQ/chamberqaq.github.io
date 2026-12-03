# Boyu Zhang — Minimal Light 学术主页

本包是原版 [Minimal Light](https://github.com/yaoyao-liu/minimal-light) Jekyll 主题的个性化配置与内容文件，而不是仿制的 HTML 页面，也不包含完整上游主题源码。通过 GitHub Pages 的 `remote_theme` 使用原版主题。

## 推荐部署方法（从原版模板开始）

1. 打开 https://github.com/yaoyao-liu/minimal-light ，点击 **Use this template → Create a new repository**。如果你还没有个人主页仓库，命名为 `你的GitHub用户名.github.io`，设置为 Public。如果已经有同名仓库，请不要新建，参照下方已有仓库方法。
2. 解压本包，将 `_config.yml`、`index.md`、`_data/`、`assets/` 上传至仓库根目录，覆盖同名文件并保留原模板中其他文件。README 可选。
3. 删除原版仓库中的 `CNAME`（避免使用作者的自定义域名）。如果存在旧 `index.html` 或 `.nojekyll`，也删除它们。不要删除 `_layouts`、`_includes`、`_sass` 或原模板的 CSS、JS 等静态文件。
4. 仓库 Settings → Pages → Build and deployment → Deploy from a branch → main / (root)，保存。实际分支名称如果不同，选择实际分支。
5. 在 Actions 中查看 Pages 构建结果，成功后访问 `https://你的GitHub用户名.github.io/`。

## 已有 github.io 仓库

备份原站点或创建备份分支。如果你已经使用 Minimal Light，直接按上面的第 2–5 步更新即可。若旧站点使用其他主题，建议先在独立分支或测试仓库尝试，并清除旧主题中冲突的布局、配置、数据或入口文件。也可将本包的文件上传到一个干净的 Pages 发布根目录，让 `remote_theme` 拉取 Minimal Light（本地没有主题源码时，需 GitHub Pages 构建环境能访问上游主题）。

## 后续修改

| 文件 | 用途 |
|---|---|
| `_config.yml` | 姓名、学校、邮箱、头像、Scholar/GitHub/CV 链接、字体和深色模式 |
| `index.md` | About Me、Research Interests、Education |
| `_data/publications.yml` | 论文作者、会议、PDF、代码、项目页、BibTeX 和可选 teaser |
| `assets/img/avatar.png` | BZ 字母占位头像，可替换为本人照片 |
| `assets/bib/*.bib` | 已公开论文的 BibTeX |

填入真实的 `canonical`、Google Scholar、GitHub、公开版 CV 链接后，取消相应注释。不建议直接公开包含电话号码或微信的求职简历。

添加论文图：将真正的论文图上传到 `assets/img/`，然后在对应论文条目下添加 `image: ./assets/img/pace.png`（示例）。原主题会自动显示图和会议标识。当前论文没有插入虚构示意图。

PACE 的 AAAI 2027 信息来自用户简历，尚未添加未核实的公开链接；BEST 和 DiMa 的作者与链接参照 PMLR 和 BEST 官方项目页。DisBack 在投，暂不展示。仅展示第一或共同第一作者会议论文。

当前文件已检查 YAML 格式和本地资源引用；由于环境无法克隆 GitHub 仓库，未运行完整 Jekyll 构建。部署后请在 GitHub Actions 检查构建日志。
