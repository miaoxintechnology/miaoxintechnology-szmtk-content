本仓库只保存题库内容和内容索引，不包含页面、脚本、样式、字体或第三方代码。

```text
data/
  library.json              题库清单、名称、分组、分类
  search_index.json         题目检索精简索引
  search_desc_rich.json     完整 Markdown 题干
  search_sol.json           解析检索文本
  search_sol_rich.json      完整 Markdown 解析
  comments.json             只读转载评论
  volumes/v_*.json          各赛事题库
images/*.png                题目配图
```

内容以 `data/library.json` 为入口。题库、搜索索引由对应代码仓库中的
`tools/build_search_indexes.py` 生成后同步到本仓库。
