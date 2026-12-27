# smallanorak · 软件定制 / AI 智能客服 / AI 转件 / OPC 数据采集

站点：<https://smallanorak.github.io/>

一页式交付主页，把四类能交付的活与对应开源项目放在同一处：软件定制与私有化部署、AI 智能客服（FAQ 治理 + 大模型补位 + 多轮 + 挂件 + 计费）、AI 转件（扫描件 / 图片 / 录音 / 视频转结构化文本与字段）、OPC / OPC UA 工业数据采集。

## 关键词（搜索用）

AI 转件、AI 转写、AI 组件、智能文档处理、OCR 识别、语音转写、版面还原、软件定制、定制开发、软件外包、系统集成、私有化部署、AI 智能客服、智能客服系统、FAQ 中台、知识库问答、大模型客服、多轮对话、网页挂件、多租户 SaaS、套餐计费、BYOK、OPC、OPC UA、OPC DA、工业数据采集、设备联网、PLC 数据对接、MES 对接、批次追溯、开源 ERP、进销存、批次效期、往来账、库存预警、中医门诊系统、门诊病历、配伍禁忌、读书平台、安卓阅读器、发布平台、本地优先、零联网工具、Java 17、Spring Boot 3、Vue 3、Python、MySQL。

## SEO 落点

| 位置 | 内容 |
| --- | --- |
| `index.html` `<title>` | 主关键词前置：软件定制 · AI 智能客服 · AI 转件 · OPC 数据采集 |
| `meta description` | 四类能力的完整一句话描述，含长尾词 |
| `meta keywords` | 50 个词组，覆盖同义与错写（AI 转件 / AI 转写 / AI 组件） |
| 正文标题结构 | `<h1>` 主关键词、`<h2>` 分能力、`<h3>` 项目名，关键词自然出现在句子中 |
| 可见关键词区 | 页面 `#keywords` 标签云，供站内搜索与人工核对 |
| 结构化数据 | JSON-LD：`WebSite` + `Person`（`knowsAbout` 列能力）+ `ItemList`（9 个开源项目） |
| `robots.txt` / `sitemap.xml` | 允许全量抓取并提交首页 |
| 仓库元数据 | GitHub About 描述与 topics 同步上述关键词 |

## 本地预览

```bash
python -m http.server 8080      # 打开 http://127.0.0.1:8080/
```

纯静态，单文件 `index.html` + `robots.txt` + `sitemap.xml`，无构建步骤，Pages 直接由 `master` 根目录发布。

## 维护约定

- 新增项目时同步三处：正文项目卡片、JSON-LD 的 `ItemList`、关键词区。
- 关键词只写真实具备的能力；能扩展但未默认支持的，在卡片「边界」里写明。
- 页面不写未上线的能力，不放会失效的演示链接。

## 许可

页面内容可自由引用，注明来源即可。
