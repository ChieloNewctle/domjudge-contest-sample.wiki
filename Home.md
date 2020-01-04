# Polygon 题目 -> PDF 题面 + DOMjudge 题目包

[Repository](https://github.com/ChieloNewctle/domjudge-contest-sample)


## Requirements

Python 3, zip, texlive-lang-chinese (debian, ubuntu).


## 使用方式

### Polygon

下载 Polygon 比赛的 Package，解压到某个目录，称之为 `<polygon-contest>` 目录。
如果需要数据等，则建议在 Windows 下运行 `doall.bat`。


## DOMjudge

### Repository

克隆 repo 后，到项目目录 `<domjudge-contest>` 中运行：
```
git submodule update --init
```
来克隆 olymp.sty。


### Poly -> DOM

在 `<domjudge-contest>` 目录中，删除 `problems/a`。
并运行 python3 -m utils.poly_contest --src_root <polygon-contest>。

接下来修改 `vars.sh`, `problems/z/problem_statement/wrap.tex` 等文件，添加新增的题目。

*注意* `wrap.tex 里 `import` 新题目请使用：
```
\import{../../a/problem_statement/}{problem}
```


### 编译与打包

如果你只关注某个特定的题目，则可以使用：
- `./compile_tex.sh <pid>`
- `./archive.sh <pid>`
来只编译和打包题目 pid。

两个脚本若不增加参数，则会以 vars.sh 的顺序进行编译和打包。


### 提示

SVG 转 PDF：
```
inkscape --file=<svg_file> --export-area-drawing --without-gui --export-pdf=<pdf_result>
```

`./archive.sh` 最后生成的 `problems/<pid>/*.zip` 则可以用来直接 Upload 到 DOMjudge 上，所以记得先检查一下内容。
