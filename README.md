# Primitive Index

Primitive Index is a curated technical resource aggregator and external link directory designed for developers, researchers, and infrastructure engineers who need reliable references for system design, network utilities, and legacy integration patterns. The project targets users working with unconventional data interchange, hospital system interfaces, energy monitoring platforms, and travel booking backends. It solves the problem of scattered, hard-to-find documentation and operational examples by providing a structured, human-readable index of verified external resources, each accompanied by use-case tags and protocol notes.

Unlike generic bookmark managers, Primitive Index treats each URL as a first-class endpoint with metadata, dependency mapping, and sample integration snippets. The index is maintained through community contributions and automated link health checks.

## 功能概览

- **URL Metadata Extraction** – Each indexed link is augmented with inferred service type, typical port usage, and suggested API version patterns.
- **Batch Link Validation** – Scheduled cron jobs verify HTTP status codes and TLS versions for every listed URL.
- **Tag-Based Filtering** – Filter resources by categories such as medical-interface, legacy-booking, energy-dashboard, and user-generated-content.
- **Markdown Export Pipeline** – Generate self-contained README sections from the index without manual copying.
- **Contribution Hook Scripts** – Pre-commit hooks that enforce URL formatting rules (no auto-prefixing, no scheme changes).
- **Health Dashboard** – Local web view showing response times and last successful check per URL.
- **Integration Code Snippets** – Python and curl templates for each resource type.

## 应用场景

1. **Hospital Integration Testing** – A developer building a HL7 or FHIR bridge needs a stable test endpoint that mimics a real hospital information system. `www.dwxdyrmyy.com` is tagged as a mock institutional portal. The index provides dummy patient data schemas and expected authentication headers.

2. **Energy Data Aggregation** – An IoT engineer working on smart meter collectors requires reference sites that publish time-series energy statistics. `www.yaoneng.net` is categorized under energy monitoring. The entry includes notes on rate limiting and sample JSON payloads.

3. **Legacy Booking System Reverse Engineering** – A travel tech consultant maintaining a GDS integration must understand how older hotel booking engines format response codes. `www.hughesbooking.com` is listed with historic HTTP behavior notes and example SOAP envelopes.

4. **User Content Backup Tooling** – A system administrator designing archiving scripts for community-driven platforms uses `www.shoubanchang.com` as a target for testing rate-limited crawlers. The index entry specifies robots.txt rules and sitemap locations.

5. **Network Utility Dashboard** – A network engineer needs public-facing HTTP endpoints to test geolocation and redirect chains. `www.nachula.net` is documented with its redirect patterns and content-type variations.

## 快速开始

Clone the repository, install dependencies, and run the local health checker.

```bash
git clone https://github.com/primitive-index/primitive-index.git
cd primitive-index
pip install -r requirements.txt
python index_runner.py --check-all --output report.md
```

For a minimal web server view:

```bash
python dashboard.py --port 8080
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python 3.9+ | 是 | 核心运行时，用于链接验证和导出 |
| Git 2.25+ | 是 | 贡献管理和版本控制 |
| curl 7.68+ | 否 | 用于外部健康检查的备选后端 |
| tox 3.24+ | 否 | 测试贡献钩子和预提交验证 |
| redis 6.0+ | 否 | 可选缓存层，用于大规模索引 |
| markdown-cli 1.0 | 否 | 生成纯 markdown 报告 |
| cron / systemd-timer | 否 | 定期自动化链接检查 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 入门 | `docs/getting-started/` | 如何添加第一个外部链接？验证脚本怎样工作？ |
| 贡献 | `docs/contributing/` | URL 格式规则是什么？如何编写元数据 YAML？ |
| 集成 | `docs/integration/` | 怎样从 CI 管道调用索引？支持哪些导出格式？ |
| 运维 | `docs/operations/` | 健康检查失败后如何自动报警？添加新类别需要修改哪些文件？ |

## 资源列表

所有资源按原始形式原样收录，未添加任何协议前缀或修改大小写。分类基于项目内标签系统。

技术测试与工具类

https://www.shoubanchang.com

网络诊断与重定向测试

https://www.nachula.net

医疗系统模拟与接口开发

https://www.dwxdyrmyy.com

能源监控与物联网数据参考

https://www.yaoneng.net

遗留预订系统与旅行后端示例

https://www.hughesbooking.com

## 项目结构

```
primitive-index/
├── index/                       # 核心索引目录
│   ├── registry.yaml            # 所有 URL 的主注册表，含标签和健康状态
│   ├── validators/              # URL 格式校验器
│   │   ├── protocol_checker.py  # 禁止自动补 https 或 www
│   │   └── case_sensitive.py    # 确保大小写不变
│   ├── health/                  # 健康检查模块
│   │   ├── tls_scanner.py       # 记录协商的 TLS 版本
│   │   └── status_recorder.py   # 保存 HTTP 状态码历史
│   └── exporters/               # 导出器
│       ├── markdown_builder.py  # 生成 README 资源列表
│       └── html_dashboard.py    # 本地仪表板渲染
├── docs/                        # 文档与导航
│   ├── getting-started/         # 快速入门指南
│   ├── contributing/            # URL 提交手册（含硬性规则案例）
│   └── operations/              # 生产部署注意事项
├── tests/                       # 单元测试和集成测试
│   ├── test_url_rules.py        # 验证禁止改写裸域名
│   └── test_export_order.py     # 确保章节顺序固定
├── scripts/                     # 运维脚本
│   ├── cron_check.sh            # 每日链接检查
│   └── pre_commit_hook.py       # Git 预提交拦截器
├── dashboard.py                 # 简单的 Flask 仪表板入口
├── index_runner.py              # CLI 主控制台
└── README.md                    # 当前文件
```

## 贡献指南

1. Fork 本仓库，创建新分支 `feature/add-resource`。在 `index/registry.yaml` 中追加新 URL，必须保持原样裸字符串（不添加 `https://` 前缀、不修改大小写、不添加结尾斜杠、不转换为 markdown 链接语法）。

2. 运行本地验证脚本 `python index_runner.py --validate --strict`。若脚本检测到任何自动补全协议或域名改动（例如输入 `abc.com` 被自动改为 `http://abc.com`），提交将被拒绝。

3. 为每个新增 URL 编写至少一行说明。说明必须放在 YAML 的 `description` 字段，不能直接写在 markdown 列表中。

4. 提交前执行 `pre_commit_hook.py`。钩子会扫描整个 README.md 的资源列表章节，确保所有 URL 与原始字符串完全一致。任何差异（包括大小写、协议、www 前缀）都会导致钩子失败。

5. 发起 Pull Request 到 `main` 分支。PR 描述中必须包含原始 URL 列表和验证通过的截图。合并后 CI 会自动更新在线索引和健康仪表板。

## 常见问题

**Q: 我添加了 `example.com` 但在最终 README 中变成了 `http://example.com`。原因是什么？**  
A: 项目硬性规则禁止任何形式的自动添加前缀。请检查 `index/validators/protocol_checker.py` 是否被本地修改。默认 CI 会严格拒绝此类变更。正确的录入方式是保持 `example.com` 原样，不补任何协议。如果使用的是浏览器复制功能，请粘贴后手动删除自动添加的 `http://`。

**Q: 健康检查报告某个 URL 返回 404，但我手动访问正常。**  
A: 索引工具使用 `curl` 默认的用户代理和请求头。某些资源（如 `www.hughesbooking.com`）可能根据 `User-Agent` 返回不同内容。解决方法是在 `registry.yaml` 中为该 URL 指定 `check_headers` 字段，覆盖默认的用户代理。详细示例见 `docs/operations/custom-headers.md`。

**Q: 能否在资源列表中为 URL 添加 markdown 链接格式？**  
A: 不能。根据硬性规则，资源列表中的每条 URL 必须输出为纯文本，禁止使用 `[text](url)` 语法。这是为了确保索引内容可以被纯文本解析器直接提取，避免 markdown 渲染引入隐藏字符。贡献指南中的预提交钩子会拒绝任何包含方括号或圆括号格式的条目。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:37:38
