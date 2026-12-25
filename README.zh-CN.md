<p align="center">
  <a href="README.md">English</a> | <strong>简体中文</strong>
</p>

# 中国股票市场数据源（cn_stock_src）

[![CI](https://github.com/tonyxianyuan/cn_stock_src/actions/workflows/ci.yml/badge.svg)](https://github.com/tonyxianyuan/cn_stock_src/actions/workflows/ci.yml)

## 简介

`cn_stock_src` 用于获取中国股票市场的实时行情、公司概况、财务报告和日 K 线数据，并以 `pandas.DataFrame` 对象返回；同时支持离线读取本地[通达信 / TDX](https://www.tdx.com.cn/)二进制数据文件。**0.2.0** 版本支持 **Python 3.11+**（已在 3.11、3.12、3.13 上测试通过）及 **pandas 2.2–3.x**（`pandas>=2.2,<4`）。

本仓库是由 [tonyxianyuan/cn_stock_src](https://github.com/tonyxianyuan/cn_stock_src) 维护的源码分发分支（Fork），**未**发布至 PyPI。

## 安装

请先安装 Python 3.11 或更高版本，然后直接从本分支安装：

```bash
# 标准运行环境（requests + pandas>=2.2,<4）
pip install git+https://github.com/tonyxianyuan/cn_stock_src.git

# 可选：为 Yahoo 安装 curl_cffi 传输层（TLS 客户端指纹模拟）
pip install "git+https://github.com/tonyxianyuan/cn_stock_src.git#egg=cn_stock_src[yahoo-tls]"
```

从本地克隆的源码目录安装（推荐用于开发及安装可选扩展依赖）：

```bash
pip install -e ".[yahoo-tls]"
pip install -e ".[dev]"        # pytest, pytest-cov, PyHamcrest, ruff, build
```

> **注意**：请**不要**直接从 PyPI 安装名为 `cn_stock_src` 的包来替代本分支；PyPI 上的分发包属于旧版上游项目。

## 使用教程与公共 API

公共门面（facade）保留了旧版的顶层函数和列结构（schema）：

- `latest(*indices, fallback=True, **kwargs)` -> 实时行情 `DataFrame`（30 列）。
- `latest_company_info(*indices)` -> 公司概况 `DataFrame`（19 列）。
- `financial_info(index, backend=None, method=None, session=None, timeout=30, fallback=True)` -> 财务报告 `DataFrame`（20 个数据列 + 整数类型 `date` 索引，按日期降序排列）。
- `daily_k_line(*indices, **kwargs)` -> **生成器（generator）**，为每个请求的股票代码产出一个日 K 线 `DataFrame`（6 个数据列 + 整数类型 `date` 索引，按日期升序排列）。
- `tdx(install_root_folder)` / `TdxDataSource(install_root_folder)` -> 本地通达信数据读取器，提供生成器方法 `read_kline`、`read_5_minute` 和 `read_1_minute`。
- 旧版适配器类仍可直接导入：`SinaStock`、`SinaStockInfo`、`TencentStock`、`NeteaseStock`、`NeteaseStockInfo`、`YahooStock` 和 `TdxDataSource`。

### 1. 实时行情（需联网；中国大陆网络可用）

```python
from cn_stock_src import latest

df = latest('sh600000', 'sz000001')  # 默认主数据源为新浪，失败时降级至腾讯
print(df.attrs['source'], list(df.index))
print(df[['name', 'price', 'close', 'open', 'volume', 'date', 'time']])
```

示例输出（盘中数值会实时变化）：

```text
sina ['sh600000', 'sz000001']
          name   price   close    open    volume      date      time
sh600000  浦发银行  12.87  14.22  13.93  334859429  20261225  14:59:59
```

### 2. 公司概况（需联网；新浪）

```python
from cn_stock_src import latest_company_info

info = latest_company_info('sh600000')
print(info.loc['sh600000', ['type', 'pinyin', 'currency']])
print(info.columns.tolist())
```

输出沿用旧版 19 字段结构，解析自新浪当前 43 字段返回报文的前 19 个字段（包含 `type`、`pinyin`、数值型比率/股本/利润字段、`currency` 以及旧版 `'unknown'` 列）。请注意，`'unknown'` 在 `info.columns` 中出现了两次，因此 `info['unknown']` 会返回一个 2 列的 `DataFrame`。

### 3. 按季度财务报告（需联网；东方财富为主数据源）

```python
from cn_stock_src import financial_info

# 默认：东方财富 F10，失败时自动降级至新浪三大财务报表 HTML 解析
fin = financial_info('sh600000')
print(fin.attrs['source'], fin.index[:3].tolist())

# 直接指定新浪 HTML 后端（不请求东方财富）：
sina_fin = financial_info('sh600000', backend='sina_report', fallback=False)
print(sina_fin.attrs['source'], len(sina_fin))
```

### 4. 日 K 线（需联网；Yahoo v8 为主数据源，支持降级）

`daily_k_line` 是一个生成器，可通过循环迭代或调用 `next(...)` 获取数据：

```python
from cn_stock_src import daily_k_line

for k in daily_k_line('sh600000', 'sz000001'):
    # k.attrs['source'] 为 'yahoo'、'sina' 或 'tencent'
    print(k.attrs['source'], len(k), k.index[0], k.index[-1], k.columns.tolist())
```

如需直接调用单一后端并传入后端专属参数：

```python
from cn_stock_src.sina import daily_k_line as sina_daily_k_line
from cn_stock_src.tencent import daily_k_line as tencent_daily_k_line
from cn_stock_src.yahoo import daily_k_line as yahoo_daily_k_line

sina_k = sina_daily_k_line('sh600000', datalen=6000, drop_zero_volume=False)
tc_k = tencent_daily_k_line('sh600000', count=640, max_pages=10)
yahoo_k = yahoo_daily_k_line('sh600000', fallback=True, use_tls_client=False)
```

### 5. 通达信（TDX）本地二进制文件（离线；无需联网）

TDX 读取器期望的文件路径结构为 `<root>/vipdoc/{sh,sz}/lday/*.day` 以及 `<root>/vipdoc/{sh,sz}/{fzline,minline}/*.{lc5,lc1}`。以下代码在临时目录中生成一个极简的模拟 `.day` 文件，并完全离线运行：

```python
import tempfile
from pathlib import Path
from struct import pack

from cn_stock_src import tdx

with tempfile.TemporaryDirectory() as root:
    lday = Path(root) / 'vipdoc' / 'sh' / 'lday'
    lday.mkdir(parents=True)
    # .day 记录格式 'IIIIIfII'：日期、开盘、最高、最低、收盘（单位：分）、成交额（float）、成交量、保留字段
    (lday / 'sh600000.day').write_bytes(
        pack('IIIIIfII', 20261224, 1400, 1450, 1390, 1430, 123456.0, 50000, 0)
        + pack('IIIIIfII', 20261225, 1430, 1460, 1410, 1440, 234567.0, 60000, 0)
    )
    day_df = next(tdx(root).read_kline('sh600000'))
    print(day_df.index.tolist(), day_df.index.name, day_df.columns.name)
```

预期输出：

```text
[20261224, 20261225] date sh600000
```

## 数据源状态与架构

状态核验日期：**2026-12-25**。所有适配器均通过共享辅助函数（`cn_stock_src.cn_stock_base.request_text`）发起 HTTP 请求，特性包括：显式字节解码（`.content.decode(...)`）、各适配器独立的浏览器 User-Agent、针对 HTTP 429/5xx 及连接/超时错误的有界指数退避与抖动（遵守数值型 `Retry-After` 响应头），以及对非 429 的 4xx 响应不进行重试。

| 数据源 | 默认角色 | 接口 / 契约说明 | `df.attrs['source']` |
| --- | --- | --- | --- |
| 新浪实时行情与公司概况 | 实时行情主源；公司概况唯一后端 | `https://hq.sinajs.cn` HTTPS 请求，携带浏览器 UA、`Referer: https://finance.sina.com.cn` 并使用 GB18030 解码；43 字段公司概况报文按前 19 字段前缀解析；单次合并请求（无分批/线程池） | `'sina'` |
| 腾讯实时行情与前复权 K 线 | 实时行情降级源；K 线第二降级源 | `https://qt.gtimg.cn/q=`（GB18030）与 `fqkline/get`（`qfq` 前复权）；采用价在量前字段布局；成交量按手 ×100 转为股，成交额按万元 ×10,000 转为元 | `'tencent'` |
| 东方财富 F10 | 财务数据主源（`financial_info`） | `datacenter.eastmoney.com`（`MAINFINADATA`、`GINCOME` 分页）配合 `emweb.securities.eastmoney.com` 资产负债表/现金流量表接口（使用 `hidctype` 令牌，每批 5 个报告期）；将元转换为旧版 `(10**5)` 列（详见下方量纲说明） | `'eastmoney'` |
| 新浪日 K 线与三大报表 HTML | Yahoo 之后的 K 线第一降级源；财务数据降级源（`sina_report` / 东方财富失败时自动触发） | `CN_MarketData.getKLineData`（`scale=240`，`datalen=6000`，不复权价格，成交量单位为股）；`vFD_BalanceSheet` / `vFD_ProfitStatement` / `vFD_CashFlow` HTML 使用标准库 `HTMLParser` 解析（GB18030，自动识别页面单位标注） | `'sina'`（K 线）/ `'sina_report'`（财务） |
| Yahoo v8 Chart | 日 K 线主源 | `query2.finance.yahoo.com/v8/finance/chart/`，显式指定 `period1=0&period2=<now>&interval=1d`（绝不使用 `range=max`）；依据 `meta.gmtoffset` 确定本地时区；在可访问环境（非中国大陆网络/代理）下提供真实 `adjClose` | `'yahoo'` |
| TDX 本地二进制 | 仅限离线本地文件 | `.day` 与 `.lc5`/`.lc1` 记录均为 32 字节对齐（`calcsize == 32`）；尾部残缺字节会发出警告并忽略；空文件返回列结构稳定的空 DataFrame；使用整数型日期/分钟索引 | 无（本地数据） |
| 网易（163） | **仅限旧版/离线测试夹具与显式指定** | 上游接口已下线/不可用（2026-12-24/25 核验返回 502/连接失败）。**绝不作为自动降级源。**仅保留用于离线旧版解析器/测试夹具或显式指定 `backend='legacy'` | 无（旧版解析器） |

## 后端选择、降级机制与配置

### 后端参数、模块默认值与环境变量覆盖

- **实时行情门面**：`latest(...)` 调用 `cn_stock_src.sina.latest(..., fallback=True)`（新浪 → 腾讯）。`NeteaseStock.latest` 与 `cn_stock_src.netease.latest` 默认使用 `backend='sina'`（走相同的新浪 → 腾讯路径），不再请求网易接口。
- **网易行情模块默认值 / 环境变量覆盖**：当 `backend=None` 时，`NeteaseStock` 优先读取 `os.environ['CN_STOCK_NETEASE_BACKEND']`，未设置时回退至模块常量 `cn_stock_src.netease.DEFAULT_BACKEND`（`'sina'`）。仅接受 `'sina'` 和 `'legacy'`，传入其他值会在网络 I/O 之前抛出 `ValueError`。修改 `cn_stock_src.netease.DEFAULT_BACKEND = 'legacy'` 可在当前进程内更改模块默认值。`backend='legacy'` 表示显式启用已退役的网易 HTTP 解析器，且绝不会被自动降级机制选中。
- **财务报告**：`financial_info(index, backend=..., fallback=True)` 与 `NeteaseStockInfo.latest` 支持 `'eastmoney'`（默认，由模块常量 `cn_stock_src.netease.FINANCIAL_DEFAULT_BACKEND` 控制）、`'sina_report'` 或 `'legacy'`。使用 `'eastmoney'` 且 `fallback=True`（默认）时，遇到 HTTP、超时、解析或空数据错误会记录 `WARNING` 日志并降级至 `sina_report`；当 `fallback=False` 时则立即抛出异常。
- **日 K 线**：顶层 `daily_k_line(*indices, **kwargs)` 会将关键字参数转发至 `yahoo.daily_k_line(index, fallback=True, drop_zero_volume=False, timeout=30, method=None, session=None, use_tls_client=False, use_cookie_crumb=False)`。当 `fallback=True` 时，降级顺序为：Yahoo → 新浪（不复权）→ 腾讯（`qfq` 前复权）。传入 `fallback=False` 可禁用降级（适用于严格需要 Yahoo 原生 `adjClose` 或测试单一数据源的场景）。
- **旧版 URL 可配置性**：显式旧版适配器从类属性 `_BASE`（包含单个 `{}` 占位符的格式化字符串）读取 URL 模板，调用方或测试代码可覆盖该属性以指向镜像或本地测试服务器：`NeteaseStock._BASE`、`NeteaseStockInfo._BASE`、`SinaStock._BASE`、`SinaStockInfo._BASE`、`TencentStock._BASE`。财务后端 `eastmoney` / `sina_report` 的接口基址定义在模块常量 `cn_stock_src.netease.eastmoney.EM_BASE`、`DC_URL` 以及 `cn_stock_src.netease.sina_report.STATEMENT_URLS` 中。

### 降级开关、告警日志与来源标签

实时行情、K 线和财务报告默认开启 `fallback=True`，以确保国内应用在主数据源被屏蔽或故障时仍能持续返回数据。每次降级切换均会通过 `logging` 输出 `WARNING` 级别日志，指明失败环节及下一个数据源。请始终通过 `df.attrs['source']` 确认实际提供数据的后端，而非做隐式假设：

| 数据接口 | `df.attrs['source']` 可能的值 |
| --- | --- |
| `latest(...)` | `'sina'` 或 `'tencent'` |
| `daily_k_line(...)` | `'yahoo'`、`'sina'` 或 `'tencent'` |
| `financial_info(...)` | `'eastmoney'`、`'sina_report'` 或无（旧版网易解析器） |

### 传输层与会话注入（`method` / `session`）

所有网络适配器与门面函数均接受 `timeout`（默认 30 秒）及注入的传输对象，便于单元测试或接入自定义代理池：

- `session=`：任何类似 `requests.Session`、暴露 `.get(url, headers=..., timeout=...)` 方法的对象。默认使用标准 `requests.get`，会自动遵守 `HTTP_PROXY` / `HTTPS_PROXY` 环境变量。
- `method=`：签名为 `(url, headers=None, timeout=None)` 的可调用对象，返回包含 `.status_code`、`.content`（bytes）和 `.headers` 属性的响应对象。针对 Yahoo，还兼容旧版单参数 `method(url)` 且返回 `.text` 响应的可调用对象。

离线 `method` 注入示例（无需联网）：

```python
from types import SimpleNamespace
from cn_stock_src.sina.sina_stock import SinaStock

# 32 个逗号分隔字段：名称、开盘/昨收/现价/最高/最低，随后补零至索引 29
fields = ['浦发银行', '10.0', '10.1', '10.5', '10.6', '9.9'] + ['0'] * 24
fields.extend(['2026-12-25', '14:59:00'])
body = 'var hq_str_sh600000="' + ','.join(fields) + '";'

def fake_get(url, headers=None, timeout=None):
    raw = body.encode('gb18030')
    assert headers['Referer'] == 'https://finance.sina.com.cn'
    return SimpleNamespace(status_code=200, content=raw, headers={})

df = SinaStock.latest(('sh600000',), method=fake_get)
assert df.loc['sh600000', 'name'] == '浦发银行'
print(df.attrs['source'], df.loc['sh600000', 'price'])
```

如需在不修改代码的情况下将 Python 流量（包括 Yahoo v8）路由至非中国大陆网络，可在运行 Python 前导出标准代理环境变量（请替换为您自己的代理主机和端口，切勿提交凭据）：

```bash
export HTTPS_PROXY=http://your-proxy-host:port
export HTTP_PROXY=http://your-proxy-host:port
```

或者通过 `session=` 传入已配置好的 `requests.Session()`（如果显式设置了 `session.proxies`，请同时设置 `session.trust_env = False`，以防被系统环境代理变量覆盖）。

## 字段语义与单位注意事项

- **实时行情中的 `close` 与 `price`**：在 `TRADE_DETAIL_COLUMNS`（以及 `latest()` 返回的 `DataFrame`）中，**`close` 表示昨收价**（沿用旧版 `yestclose` 语义），**`price` 表示当前/最新价**。`open`、`high`、`low`、`price` 以及买卖盘口价格单位均为元；`volume` 及盘口挂单量单位均为**股**；`amount` 单位为**元**。新浪显式映射第 3 字段（`price`）与第 2 字段（昨收）；腾讯将第 3 字段映射为 `price`、第 4 字段映射为 `close`，并将按手计的成交量乘以 100、将万元计的成交额乘以 10,000。腾讯从索引 33/34 读取 `high`/`low`（价在量前布局）。未知或停牌的空行情会被跳过（记录 `INFO` 日志）；格式异常的非空行在新浪后端会抛出 `ValueError`，在腾讯后端则会发出警告并跳过。
- **财务数据结构与 `NaN`**：`financial_info` 返回旧版 `NETEASE_STOCK_INFO_COLUMNS` 契约（20 个数据列，`'date'` 从数据列移至整数型 `YYYYMMDD` 索引并按降序排列）。缺失的数值单元格在 `float` 列中表示为 `NaN`；仅 `'name'` 为文本列。
- **东方财富字段映射与量纲说明**：东方财富以“元”为单位返回的金额字段，在写入列名以 `(10**5)` 结尾的旧版列时统一除以 **1000**（遵循 0.2.0 迁移工单契约——列名后缀属于历史遗留命名，并非精确的单位声明）。`main business income(10**5)` 映射自营业总收入（`TOTAL_OPERATE_INCOME`，回退至 `TOTALOPERATEREVE`），而非网易已下线的狭义主营业务收入。`main business profit(10**5)` 为**派生近似值**：存在 `OPERATE_COST` 时取 `(TOTAL_OPERATE_INCOME - OPERATE_COST) / 1000`，否则回退至 `(TOTAL_OPERATE_INCOME - TOTAL_OPERATE_COST) / 1000`，均缺失时为 `NaN`。每股收益（EPS）、每股净资产（BPS）、每股经营现金流及加权净资产收益率（ROE）不进行缩放。
- **新浪 `sina_report` 量纲与字段覆盖差异**：新浪财务报表页面会在页内声明单位（经核验的抓取样本为 `单位：万元`）。解析器会将金额统一换算为**万元（10,000 元）**——`万元` 乘以 1.0、`元` 乘以 0.0001——并填入相同的 `(10**5)` 命名旧版列中。因此，其金额数值量级比东方财富的 `/1000` 约定**小 10 倍**；切勿在未做量纲换算的情况下混用两个后端的数据行。EPS 为自然单位（`元/股`）。`main business profit`、BPS、ROE（`net assets yield weighted (%)`）、每股经营现金流及扣非净利润在这三张 HTML 报表中均不存在，因此有意留作 `NaN`（记录 `INFO` 日志）。`main business income` 映射自 `营业总收入`（通用模板）或 `营业收入`（银行模板）；所有标签均按标准化文本匹配，而非依赖行号位置。
- **K 线列结构与 `adjClose` 近似说明**：K 线 `DataFrame` 包含 6 个数据列 `['open', 'high', 'low', 'close', 'volume', 'adjClose']`，以升序整数 `date`（`YYYYMMDD`）作为索引，且 `columns.name == index`。原生 Yahoo v8 从 `adjclose` 指标提供真实的复权收盘价（按键名查找，绝不依赖数组下标）。降级后端则对 `adjClose` 采用近似处理：**新浪在未复权价格上直接令 `adjClose = close`**（除权除息会产生价格跳空）；**腾讯本身返回前复权（`qfq`）OHLC 价格并令 `adjClose = close`**。因此，新浪与腾讯的 `adjClose` 在复权基准上与 Yahoo 的历史复权收盘价存在差异。成交量单位均为股。
- **K 线历史长度限制与 `drop_zero_volume`**：Yahoo 请求全量历史数据（`period1=0` 至今，2001 年上市股票约 6,300 根日线）。新浪默认获取最近 `datalen=6000` 根日线。腾讯默认按每页 `count=640`、最多 `max_pages=10` 页向历史分页，上限**约 6,400 根日线**（末页不足时更少；重叠边界日期会自动去重并按升序排列）。所有后端均默认 `drop_zero_volume=False`，即**保留**零成交量交易日（如停牌日）；传入 `drop_zero_volume=True` 可将其过滤。
- **Yahoo 403 地域封锁与 TLS 指纹识别的区别**：Yahoo Finance 会对中国大陆出口 IP 返回 **HTTP 403 地域封锁页面**（通过响应体特征识别，并直接抛出 `CnStockGeoBlockError` 且不重试）。这属于 **IP 地理位置封锁，而非 TLS 指纹识别**——安装 `yahoo-tls` 并传入 `use_tls_client=True`（`curl_cffi` Chrome 指纹模拟）**无法**绕过地域封锁。获取原生 Yahoo 数据与真实 `adjClose` 的正确方式是将 Python 网络流量经由非中国大陆出口转发（通过代理环境变量或具备正常 TLS 握手的非大陆 `session`；注意 `requests` 使用自有 TLS 栈，部分代理可能出现间歇性握手问题）。同时，默认的 `fallback=True` 会捕获地域封锁，输出告警日志并返回新浪或腾讯数据，且准确标注 `attrs['source']`。传入 `use_cookie_crumb=True` 仅对**非地域封锁**导致的 401/403 响应有效（获取 `fc.yahoo.com` Cookie 与 `/v1/test/getcrumb`，并复用同一会话携带 crumb 最多重试一次）；遇到 `CnStockGeoBlockError` 时会跳过该流程。

## 测试、代码检查与发布验证

默认的 `pytest` 运行为**纯离线模式**（`pyproject.toml` 中配置了 `addopts = "-m 'not live'"`），仅回放录制好的本地夹具（GB18030 行情、43 字段公司概况、东方财富/新浪财务报文、Yahoo v8 JSON、新浪/腾讯 K 线与行情抓包、TDX 二进制文件）：

```bash
ruff check .
python -m pytest -m "not live"
python -m build
```

可选的在线冒烟测试标记为 `live`，可通过 `pytest -m live` 完整收集；当显式运行且测试失败时会**明确报错**（绝不静默跳过）：

```bash
# 使用当前环境网络运行完整在线测试套件（中国大陆直连 IP 会验证 Yahoo 地域封锁降级逻辑）：
pytest -m live

# 强制通过非大陆代理验证原生 Yahoo v8（若代理无法访问 Yahoo 则直接失败）：
CN_STOCK_TEST_PROXY=http://your-proxy-host:port pytest -m live test/test_live_sources.py -k yahoo
```

在线测试覆盖新浪行情/公司概况、东方财富财务数据、TDX（模拟文件或 `CN_STOCK_TEST_TDX_ROOT`）、Yahoo v8 原生与地域封锁降级，以及 K 线和实时行情的降级链路。所有可用选项请参阅 `test/test_live_sources.py` 的文档字符串。

CI（`.github/workflows/ci.yml`）会在每次 push 和 PR 时自动运行：

- `test`：在 `ubuntu-latest` 上覆盖 Python 3.11 × pandas 2.2/3.1、Python 3.12 × pandas 2.2/3.1、Python 3.13 × pandas 2.2/3.1（显式限定 `pandas>=2.2,<2.3` 与 `pandas>=3.1,<3.2`），运行 `ruff check .` 以及带 `-W error::DeprecationWarning -W error::FutureWarning` 的离线 `pytest`。
- `build`：构建 sdist 与 wheel 包，检查 wheel 中是否包含 `LICENSE`，在全新虚拟环境中安装 wheel，验证许可证元数据文件，并在源码目录外运行导入及 `TdxDataSource` 冒烟测试。
- `live`：信息性任务（`continue-on-error: true`），**仅**通过手动 `workflow_dispatch` 触发（绝不在 push/PR 时运行），且无需任何仓库密钥（secrets）。

### 手动在线冒烟测试记录（2026-12-25）

于 **2026-12-25** 在 Python 3.13.14 / pandas 3.1.2 / Windows x86_64 环境下完成验证（除非另有说明，所有命令均以退出码 0 结束，结果均为 **6 passed, 0 skipped**）：

- 非大陆代理环境（`pytest -m live` / 指定文件运行）：**6 passed** — 新浪、东方财富、TDX 与原生 Yahoo v8（`source='yahoo'`）全部在线通过。
- 中国大陆直连网络路径（清除代理环境变量，取消设置 `HTTPS_PROXY`/`HTTP_PROXY` 等）：Yahoo v8 在 `fallback=False` 下按预期因 HTTP 403 抛出 `CnStockGeoBlockError`；默认 `daily_k_line` 记录降级告警并返回新浪数据（`source='sina'`）。无代理环境变量下的完整在线套件同样 6/6 通过（Yahoo 测试验证了降级标签；新浪、东方财富和腾讯无需代理）。
- 反向验证（配置不可达的 `CN_STOCK_TEST_PROXY`）：Yahoo 在线测试以非零退出码失败（未静默跳过），确认了明确报错（fail-loud）行为。
- 同一出口 IP 短时间内连续重复探测时，观察到腾讯 `fqkline/get` 上游间歇性返回 WAF 响应（HTTP 501）；K 线腾讯降级在线测试明确报错失败（非零退出码、未跳过），而新浪降级及其他在线检查继续通过。这反映了上游限流/WAF 防护机制，而非测试静默跳过。
- 离线验证：通过 monkeypatch 将 `socket.socket.connect`、`connect_ex` 和 `socket.create_connection` 替换为抛出 `OSError` 后，仍得到 **59 passed, 6 deselected**，证实默认测试不发起任何网络连接。

如需反馈问题，请访问：
https://github.com/tonyxianyuan/cn_stock_src/issues

## 许可证与致谢

本仓库 Fork 自 Cedric Zhuang 的 [jealous/cn_stock_src](https://github.com/jealous/cn_stock_src)，原项目在 `setup.py` 和 PyPI 元数据中声明采用 BSD 许可证。

本分支采用 BSD 3-Clause 许可证分发；完整许可协议文本及版权声明请见 [LICENSE](LICENSE)。