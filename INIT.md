# Markdown 多目录对比浏览工具 (MDCompareReader)

## 项目概述
构建一个 CLI 工具，递归扫描文件夹中的 Markdown 文件，按相对路径匹配对应文件，生成支持多栏对比浏览的静态 HTML 站点。

### CLI 命令核心功能
init : 创建 compare.config.js、contents.md模板。并输出这几个文件的目的和配置方法。
create : 根据contents.md的 markdown#目录层级 创建层级文件夹和目录，文件夹名称用目录名称。所有文件夹创建base.md文件，并将contents.md的标题写在其中。根据compare.config.js中的 comparelist 字符串数组，在所有的叶文件中创建相同文件夹，并在文件夹中创建base.md
gen {文件夹} :  文件夹可相对路径，可绝对路径。在文件夹的统计目录，创建  '{文件夹}CompareReader'文件夹，文件夹中含有.md文件聚合生成的html，生成规则在下方详细描述。
gen : 等于 gen . 命令
read : 调用gen生成 html 后，使用webServer提供浏览服务。并在控制台输出浏览网址，并尝试自动调用浏览器打开网址。按ctrl+c结束浏览。
help : 提供命令讲解

compare.config.js文件，中comparelist数组作为对比书籍。例:comparelist=['java','go','rust','ts']
contents.md文件，#一级标题，视为书名。#二级标题，视为章名。

### markdown转html的生成规则
gen 命令指定的目录为md根目录（0级）。
根据根md根目录下的base.md生成书扉页。在扉页后提供目录，点击可跳转。
右上角提供设置，点击后可以给 comparelist勾选，排序。
每个文件夹中的base.md正常渲染，将文件夹中的[comparelist]文件夹中的base.md按设置的顺序并排渲染。将目录中的子目录作为章节内容递归渲染。
生成的html左侧有跟随可点击跳转目录，目录根据层级后退一格，目录一级可折叠。

## 技术栈
- **Runtime**: Node.js 18+
- **Language**: TypeScript 5.0（严格模式）
- **Markdown 引擎**: Marked（轻量，支持扩展）+ highlight.js（代码高亮）
- **构建工具**: Vite（用于开发服务器和打包）
- **样式**: Tailwind CSS（确保导出文件独立运行）
