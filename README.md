# 山东大学 LaTeX 简历模板

> 本模板基于 CSW33 的 BSD 3-Clause 开源简历模板二次开发，并参考了 [LeyuDame/BNUCV](https://github.com/LeyuDame/BNUCV) 的 BNU LaTeX 简历模板代码。原模板版权归 CSW33 所有，本修改版同样以 BSD 3-Clause 协议发布（详见 [LICENSE](./LICENSE)）。

## 主要改动（相对原模板）

- **主题色**：由原先的蓝色（NPU Blue）更换为「山大红」 `RGB(156, 12, 19)`，对应 LaTeX 颜色变量 `\SDU_Red`，应用于页眉页脚、校徽背景、章节图标等所有品牌元素。

# 编译方式及注意事项

- 记得看[tex文件](./example-main.tex)开头的前言。
- 本地编译记得用`XeLaTeX*3`，即三次`XeLaTeX`进行编译，否则无法正确显示照片。（某些时候两次也可以）
- Overleaf上直接选择`XeLaTeX`即可。（左上角Menu->Settings->Compiler）

- 新建页面不再需要手动添加页脚，页眉，背景了，bug已解决。

- 章节的排序可以自行更改，也可以直接删除不要的部分。
- 表格内容可自行拓展。

- LaTeX正文里出现下划线`_`，`&`，`%`等标点，记得加反斜杠转义->`\_`，`\&`，`\%`，例：

```latex
holy_shit 		% 错误
Android&IOS		% 错误
60%Accuracy		% 错误

holy\_shit		% 正确
Android\&IOS	% 正确
60\%Accuracy	% 正确
```



# 页面预览

![](readme_images/example-1.png)

![](readme_images/example-2.png)

![](readme_images/example-3.png)

