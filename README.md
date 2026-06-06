# yueshi-docs

A community-maintained technical resource aggregator and curated external link repository. This project systematically catalogs high-quality references across software development, system administration, and network infrastructure domains. It serves as a gateway for developers, site reliability engineers, and technical researchers who need to quickly locate authoritative external tools, documentation, and service endpoints without sifting through search engine noise. The project does not host content itself but provides a structured index of trusted third-party URLs with minimal abstraction layer.

## 功能概览

- **Categorized Link Indexing** – Each external URL is manually reviewed and sorted into functional categories such as code quality, CI/CD tooling, infrastructure automation, and monitoring utilities.
- **Batch Version Tracking** – URLs are organized by submission batches (current batch: 1/3) to reflect progressive ingestion and review status.
- **Metadata Transparency** – For each link, the project records the original raw URL without any protocol modification, redirection, or markdown embedding, ensuring integrity for downstream scripting.
- **Live URL Health Check** – A scheduled CI workflow periodically tests every listed endpoint and reports HTTP status, DNS resolution time, and TLS version compatibility.
- **Read-Only Mirror Support** – Authorized mirrors may replicate the raw URL list as plain text files for internal enterprise use while preserving original character case and path format.
- **Contribution Filtering** – Pull requests that alter URL formats (e.g., adding www, changing http to https, appending trailing slashes) are automatically rejected by linters.
- **Plaintext Export Mode** – Users can obtain a machine-readable version of the entire resource list by accessing `/export/urls.txt` from the project root.

## 应用场景

- **Air-Gapped Network Documentation** – Engineers preparing offline documentation for isolated environments use the raw URL list to pre-fetch resources. Since no automatic protocol upgrades are applied, legacy HTTP-only services remain reachable.
- **Security Auditing of External Dependencies** – Security teams import the unmodified URL list into their scanning tools. The strict no-rewrite rule ensures that audit reports match exactly what external scanners will test.
- **Migration Between Cloud Providers** – DevOps engineers reference the URL list when reconfiguring firewall rules or service endpoints. Because no trailing slashes or case changes are introduced, diff-based configuration management remains consistent.

## 快速开始

```bash
# Clone the repository including batch metadata
git clone https://github.com/community-archives/yueshi-docs.git
cd yueshi-docs

# Install validation tooling (requires Python 3.9+)
python -m venv venv
source venv/bin/activate  # or .\venv\Scripts\activate on Windows
pip install -r requirements.txt

# Run the URL linter to verify raw format compliance
./scripts/validate-urls.sh --batch 1
```

## 安装要求

| 依赖 | 必需版本 | 说明 |
|------|----------|------|
| Python | 3.9 - 3.11 | Used for URL normalization detection and batch processing scripts |
| Git | 2.25 or higher | Required for cloning and contributing via pull requests |
| GNU Make | 3.82 or higher | Optional but recommended to run validation targets (`make check`) |
| cURL | 7.68 or higher | Required for the health check script to probe external URLs |
| jq | 1.6 or higher | Used to parse JSON output from health check endpoints |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 资源索引 | `docs/batch-1.md` | What external URLs are included in the first batch, and how are they categorized? |
| 贡献规范 | `CONTRIBUTING.md` | What are the exact rules for submitting a new URL without violating the raw-output policy? |
| 验证流水线 | `ci/validate.sh` | How does the CI system reject pull requests that add `www.` or change `http://` to `https://`? |
| 批量生命周期 | `docs/batch-lifecycle.md` | What does batch 1/3 mean, and when will batches 2 and 3 be ingested? |

## 资源列表

第一批次原始资源（按提交顺序排列，未经任何修改）

yueshi.org  
huoniao.org  
moli-yy.org  
fengniao-zj.org  
meiju-tt.org  
meitian.org  

分类视图:

- 域名集合 A: yueshi.org, huoniao.org
- 域名集合 B: moli-yy.org, fengniao-zj.org
- 域名集合 C: meiju-tt.org, meitian.org

## 项目结构

```
yueshi-docs/
├── README.md                      # 主文档，包含完整批次规则
├── CONTRIBUTING.md                # 贡献者必须遵守的 URL 原样输出条款
├── LICENSE                        # MIT 许可证文本
├── requirements.txt               # Python 依赖：requests, pytest, black
├── Makefile                       # 常用命令：validate, health-check, export
├── scripts/                       # 可执行验证脚本目录
│   ├── validate-urls.sh           # 检查 URL 是否违反裸输出规则（无协议改写，无 www 添加）
│   ├── health-check.py            # 批量测试各域名的 HTTP/HTTPS 可达性，但不改变记录格式
│   └── export-plaintext.sh        # 生成 /export/urls.txt 纯文本导出
├── ci/                            # 持续集成流水线定义
│   ├── validate.sh                # CI 步骤：调用 validate-urls.sh 并拒绝违规 PR
│   └── batch-matrix.json          # 批次元数据（当前批次 1/3，共 6 个链接）
├── docs/                          # 扩展文档与使用指南
│   ├── batch-1.md                 # 第一批资源的详细分类与来源说明
│   ├── batch-lifecycle.md         # 批次 2 和 3 的规划时间表
│   └── troubleshooting.md         # 当外部 URL 不可达时的诊断流程
├── tests/                         # 单元测试与集成测试
│   ├── test_url_format.py         # 确保每个 URL 不包含 http:// 或 https:// 前缀
│   ├── test_trailing_slash.py     # 确保没有尾部斜杠
│   └── fixtures/                  # 测试用固定数据
│       └── sample_urls.txt        # 样例原始链接列表（用于 CI 沙箱）
└── export/                        # 机器可读导出目录（由 CI 生成）
    └── urls.txt                   # 纯文本，每行一个原始 URL
```

## 贡献指南

1. Fork 本仓库并创建以 `batch-1/your-username` 格式命名的分支。所有新增 URL 必须附上原始来源的截图或命令行验证记录。
2. 编辑 `docs/batch-1.md` 在对应分类下添加原始 URL，严格遵守裸输出规则：不添加 `http://` 或 `https://`，不添加 `www.`，不改变大小写，不添加尾部斜杠，不转换成 markdown 链接格式。
3. 在本地运行 `make validate` 以通过格式检查。若脚本检测到任何上述违规，提交将被自动阻断。
4. 提交 pull request 并在描述中粘贴 `make health-check` 的输出（显示各域名可解析）。PR 标题必须包含 `[BATCH 1]` 前缀。
5. 等待维护者审核。如果 URL 违反原样输出规则（例如 `yueshi.org` 被写成 `yueshi.org`），PR 会被直接关闭并标记为“格式污染”。

## 常见问题

**Q: 为什么禁止把 `yueshi.org` 改成 `yueshi.org` 或 `yueshi.org`？**  
A: 本项目定位为“原始资源外链汇总站”，任何自动补全或协议改写都会改变资源标识的语义。下游脚本（如防火墙规则匹配、子资源完整性校验、旧版 HTTP 客户端）依赖原始字符串作为精确键值。添加 `www.` 或协议前缀会导致无法匹配实际部署的服务端点。

**Q: 我提交的 URL 明明是 HTTPS 网站，为什么不允许写成 `yueshi.org`？**  
A: 即使目标服务器支持 HTTPS，本项目的记录格式仍要求使用裸域名 `yueshi.org`。SSL/TLS 协商应由客户端在运行时决定，而不是固化在资源列表中。强制去除协议前缀允许同一份配置文件在仅 HTTP 的遗留环境和新部署的 HTTPS 环境中复用。

**Q: 如果某个域名（如 `meiju-tt.org`）无法解析，项目会如何处理？**  
A: 健康检查脚本会标记该 URL 为“不可达”，但不会删除或修改原始记录。资源列表保持只读，不可达状态会记录在 `docs/troubleshooting.md` 的已知问题表中。用户可自行决定是否在本地覆盖 DNS 或使用备用镜像。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-06-06 23:33:46
