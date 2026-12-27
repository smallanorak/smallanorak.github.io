# smallanorak · 软件定制 / AI 智能客服 / AI 转件 / OPC 采集 / ERP 与研发工具链

站点：<https://smallanorak.github.io/>

一页式交付主页，把能承接的六类活与对应开源项目放在同一处：

| 能力域 | 说明 | 对应仓库 |
| --- | --- | --- |
| 行业业务系统 / ERP 与门店门诊 | 进销存、批次效期、往来账、库存预警、经营报表；门诊的患者档案、病历模板、方剂与配伍禁忌、收费与回访 | [liteerp](https://github.com/smallanorak/liteerp) |
| AI 智能客服 / 知识中台 | FAQ 治理、知识库问答、多轮流式、网页挂件、坐席转接、多租户与套餐计费 | [faq-platform](https://github.com/smallanorak/faq-platform) |
| AI 转件 | 扫描件、图片、录音、视频转成可检索、可入库的结构化文本与字段 | 站点能力卡（可落到具体业务系统） |
| OPC / OPC UA 工业数据采集 | 位号建模、采集频率与断线缓存、清洗入库、对接 ERP 与报表 | 与 ERP、看板项目配合落地 |
| 研发效能与发布工具链 | 轻量发布平台；AI 编码流水线 Skill 包、用例生成与上线门禁 | [deploy-hub](https://github.com/smallanorak/deploy-hub)、[devpipeline-skills](https://github.com/smallanorak/devpipeline-skills) |
| 桌面 / 移动 / 小程序应用 | Windows 桌面、安卓原生、H5 与小程序，本地优先、离线可用 | [vaultbox](https://github.com/smallanorak/vaultbox)、[todotime](https://github.com/smallanorak/todotime)、[xiushenji-app](https://github.com/smallanorak/xiushenji-app)、[reading-platform-android](https://github.com/smallanorak/reading-platform-android)、[structure-scan](https://github.com/smallanorak/structure-scan) |

## 关键词（搜索用）

AI 转件、AI 转写、AI 组件、智能文档处理、OCR 识别、语音转写、版面还原、结构化抽取、软件定制、定制开发、软件外包、系统集成、私有化部署、信创适配、单机部署、数据不出内网、AI 智能客服、智能客服系统、FAQ 中台、知识库问答、大模型客服、多轮对话、网页挂件、坐席转接、会话质检、多租户 SaaS、AppID Secret 接入、套餐计费、用量计费、BYOK、OPC、OPC UA、OPC DA、Modbus、工业数据采集、设备联网、PLC 数据对接、MES 对接、批次追溯、实时看板、开源 ERP、进销存、批次效期、往来账、库存预警、经营报表、门店系统、中医门诊系统、门诊病历、方剂、配伍禁忌、收费与回访、发布平台、CI CD、Agent Skill、AI 编码、Claude Code、Qoder、Kiro、测试用例生成、上线门禁、Electron 桌面、Windows 应用、安卓 App、Kotlin、小程序、H5、离线可用、断点续传、本地优先、零联网工具、密码管理、待办提醒、记账、阅读器、Java 17、Spring Boot 3、Vue 3、Python、MySQL、SQLite。

## SEO 落点

| 位置 | 内容 |
| --- | --- |
| `index.html` `<title>` | 主关键词前置：软件定制 · AI 智能客服 · AI 转件 · OPC 采集 · ERP 与研发工具链 |
| `meta description` | 六类能力的完整一句话描述，含长尾词 |
| `meta keywords` | 80 余个词组，覆盖同义与错写（AI 转件 / AI 转写 / AI 组件） |
| 正文标题结构 | `<h1>` 主关键词，`<h2>` 分能力域与项目区，`<h3>` 项目名，关键词自然出现在句子中 |
| 可见关键词区 | 页面 `#keywords` 标签云，供站内搜索与人工核对 |
| 结构化数据 | JSON-LD：`WebSite` + `Person`（`knowsAbout` 列能力）+ `ItemList`（9 个开源项目） |
| `robots.txt` / `sitemap.xml` | 允许全量抓取并提交首页 |
| 仓库元数据 | GitHub About 描述与 topics 同步上述关键词 |
| 分享封面 | `assets/og-cover.png`（1200×630），由 `og:image` / `twitter:image` 引用 |

## 本地预览

```bash
python -m http.server 8080      # 打开 http://127.0.0.1:8080/
```

纯静态，单文件 `index.html` + `robots.txt` + `sitemap.xml` + 一张分享封面，无构建步骤，Pages 直接由 `master` 根目录发布。

## 维护约定

- 新增项目时同步四处：正文项目卡片、JSON-LD 的 `ItemList`、关键词区、本 README 的能力域表。
- 关键词只写真实具备的能力；能扩展但未默认支持的，在卡片「边界」里写明。
- 页面不写未上线的能力，不放会失效的演示链接。

## 许可

页面内容可自由引用，注明来源即可。
