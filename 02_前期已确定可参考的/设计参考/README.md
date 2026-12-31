# 设计新款参考 · 框架

来源：Pinterest 看板
- dan: https://www.pinterest.com/danforwork101/dan/
- ringjuju: https://www.pinterest.com/danforwork101/ringjuju/

## 目录结构
```
设计参考/
├─ dan/            看板 dan 的参考图（已下载示例 24 张）
├─ ringjuju/       看板 ringjuju 的参考图（待抓取）
├─ _all_pins.json  已识别的 pin 列表（看板名 → [{id, url, fb}]）
├─ _index.csv      已下载图片清单：file, board, pin_id, source_url
└─ README.md
```

## 命名规则
`<看板名>_<3位序号>_<pinid前8位>.jpg`
例如 `dan_001_f3de770e.jpg`。
- 序号按看板抓取顺序递增（001 起）
- pin id 是 Pinterest 的稳定 ID，方便以后查重 / 追溯原图

## 后续自动化计划
1. 打开看板页面滚动加载，收集全部 pin（当前 dan 已识别 241 条，见 `_all_pins.json`）
2. 按 pin id 去重（对比已有文件/清单），只下载新增
3. 优先下载 736x（失败回退 236x/474x），校验为有效图片
4. 自动编号写入对应看板文件夹、追加 `_index.csv`
5. 看板名 = URL 最后一段（dan / ringjuju …），新增看板只需加链接

## 备注
- ringjuju 看板在无登录的自动化浏览里会被跳转到 Pinterest 商家中心（show_error），暂时抓不到；可能需要公开看板权限或手动导出。
