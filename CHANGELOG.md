# Changelog

本文件记录 `choneer/myaml` 相对上游模板的个人化调整。

## 2026-12-18（续2）

- 自建节点1/2/3 过滤器：`🇺🇸 US-VMISS`（已过期删除）换为 `🇺🇸 US-DMIT`（新购 DMIT 洛杉矶），并移除 `🇺🇸 US-RN`（RN 只保留在链式落地/链式前置等链式组），Full/Lite YAML+INI 同步，SublinkPro 模板已更新。

## 2026-12-18（续）

### 模板审查修正

- Lite 规则集源由 `testingcf.jsdelivr.net` 统一为 `api.asailor.org`，与 Full 一致。
- Full / Lite 全部 url-test 组加 `lazy: true`（INI 格式无法表达 lazy，此为已知差异）。
- 落地节点标识已变更：`链式落地` 现匹配 `US-RN` / `DE-ZGO`，不再是 `小鸡`；自动选择与地区组的排除名单仍保留 `小鸡` 以防旧节点混入。下文历史条目中的 `小鸡` 为当时约定。

## 2026-12-18

### 同步线上订阅模板（SublinkPro `myaml1119` / `myamlite1119`）

- `config/OpenClash_Full.yaml` ← 线上模板 `myaml1119`（25,392 字节 / 1,515 行，模板侧更新时间 2026-12-02 09:18）
- `config/OpenClash_Lite.yaml` ← 线上模板 `myamlite1119`（14,101 字节 / 752 行，同时间）
- Full：策略组 **55 → 63**、分流规则 **51 → 60**。新增 `69yun自动选择`、`pass自动选择`、`链式前置-RN`、`链式前置-DE`、`自建节点1/2/3`、`Cloudflare`、`微软Rewards`；原 `链式前置` 拆为 `-RN` / `-DE` 两个。
- Lite：策略组 **24 → 36**、分流规则 **27 → 40**。新增 `69yun自动选择`、`pass自动选择`、`链式前置-RN/-DE`、`自建节点1/2/3`、`Cloudflare`、`ChatGPT`、`Copilot`、`AI服务`、`微软Rewards`、`⏬ PT站点` 等。
- 新增分流：`GEOSITE,cloudflare`；`微软Rewards` 系列（`bing.com`、`www.bing.com`、`c.bing.com`、`rewards.bing.com`、`rewards.microsoft.com`、`rewardsplatform.microsoft.com`）；Lite 另加 `GEOSITE,category-ai-!cn`、`GEOSITE,openai`、`GEOSITE,category-pt` 等。
- DNS 段随模板改为 `system://`（仓库此前为显式 LAN DNS：`192.168.10.1`、`114.114.114.114`、`119.29.29.29`、`119.28.28.28`、`223.5.5.5`）。如需保留旧写法，可从本次提交之前的 git 历史取回该段。
- **INI 已同步对齐**：`OpenClash_Full.ini` / `OpenClash_Lite.ini` 与上面两份 YAML 一致 —— Full 63 组 / 60 条规则，Lite 36 组 / 40 条规则。
- 对齐方式：以旧 INI 为骨架，规则按新 YAML 顺序重写、策略组按新 YAML 定义更新，并保留原有约定（Lite 的 IP 类提供者仍用 `clash-classic` + `Classical_IP.yaml`；`链式前置` 系组保留排除 `小鸡` 的前缀；url-test 的 filter/exclude-filter 转 `^(?!.*(?:…)).*` 形式）。
- 校验：先用「旧 YAML → 旧 INI」重建，自检与旧 INI 逐字节一致后再生成新文件；生成后检查「规则目标组全部存在、无重复组名、组内 `[]` 引用全部可解析」，三项均通过。

## 2026-09-18

### 新增自有域名独立策略组

- Full / Lite 均新增 `自有域名` 策略组。

- 新增高优先级规则 `DOMAIN-SUFFIX,choner.eu.org,自有域名`，覆盖 `choner.eu.org` 本身及其全部子域名，避免继续落入 `漏网之鱼`。

- `自有域名` 默认优先选择 `手动选择`，同时可独立切换 `全球直连`、自动选择、地区节点和 `链式落地`。

- Full / Lite 的 YAML 与 INI 已同步更新。

- 新增长期维护要求：同一版本的 YAML / INI 必须同步修改，禁止只改其中一种格式。

- 更新后 Full 为 55 个策略组、51 条分流规则；Lite 为 24 个策略组、27 条分流规则。

### 新增 INI 对应版本

- 新增 `config/OpenClash_Full.ini`，与 `OpenClash_Full.yaml` 的分流规则、策略组、默认候选顺序和节点筛选逻辑保持等效。
- 新增 `config/OpenClash_Lite.ini`，与 `OpenClash_Lite.yaml` 的分流规则、策略组、默认候选顺序和节点筛选逻辑保持等效。
- INI 用于 subconverter/订阅转换；DNS、`external-controller`、`profile`、监听端口等 Mihomo 运行参数仍由 YAML 或 OpenClash LuCI 管理。
- Full INI 共 54 个策略组；Lite INI 共 23 个策略组。
- 已检查 INI 内规则目标与策略组引用，无缺失引用。

## 2026-08-14

### Full / Lite 双版本

- 原 `config/OpenClash.yaml` 重命名为 `config/OpenClash_Full.yaml`。
- Full 明确对应上游 `cfg/Custom_Clash_Full.ini`。
- 新增 `config/OpenClash_Lite.yaml`，基于上游最新 `cfg/Custom_Clash_Lite.ini` 与官方对应 YAML 结构编写。
- Lite 保留上游轻量版的基础分流定位，仅保留 GitHub、Google、Apple、Microsoft、Steam、游戏平台、测速、漏网之鱼和非标端口等基础策略。
- Lite 地区组精简为香港、美国、日本、新加坡、台湾、韩国。
- Lite 规则提供者跟随上游当前方案，Domain/IP 优先使用 MRS，复合/端口规则使用 Classical YAML。

### Lite 个人化调整

- 保留 `手动选择`、`手动选择2`、`手动选择3`，三个手动组均使用 `include-all: true`，可以直接选择实际节点。
- 保留 `链式前置`，并支持 `DIRECT`。
- 保留 `链式落地`，仅匹配名称包含 `小鸡` 的节点。
- 自动选择和六个 Lite 地区组均排除 `小鸡`，避免落地节点混入普通/前置节点。
- 三个手动组不排除 `小鸡`，仍可直接手动选择落地节点。
- `漏网之鱼` 继续默认优先选择 `手动选择`。
- `非标端口` 继续默认优先选择 `全球直连`。
- DNS、Fake-IP、控制器等运行参数沿用当前 Full 中已经实际使用的设置。

### 校验

- Lite YAML 可正常解析。
- Lite 共 23 个策略组、26 条分流规则、8 个规则提供者。
- 策略组引用检查通过，无缺失引用。
- 规则目标引用检查通过，无缺失策略组引用。

## 2026-08-12

### 初始化仓库

- 建立个人自用 OpenClash 配置仓库。
- 上游来源：`Aethersailor/Custom_OpenClash_Rules`。
- 原始模板参考：`cfg/Custom_Clash_Full.ini`。

### 策略组调整

- 保留原 `手动选择`。
- 新增 `手动选择2`。
- 新增 `手动选择3`。
- 三个手动选择组均保留 `include-all: true`，可直接选择 OpenClash 注入的实际节点。

### 链式代理相关

- `机场前置` 重命名为 `链式前置`。
- `链式前置` 增加 `DIRECT` 选项。
- `美国落地` 重命名为 `链式落地`。
- `链式落地` 改为仅匹配名称包含 `小鸡` 的节点。
- 普通自动选择及地区节点组排除名称包含 `小鸡` 的节点，避免落地节点混入链式前置候选。
- `手动选择`、`手动选择2`、`手动选择3` 不排除 `小鸡`，因此仍可直接选择具体落地节点。
- 完整链式关系由 OpenClash 外部链式配置负责，约定为：`链式前置 → 链式落地`。

### 个人使用习惯

- `漏网之鱼` 默认优先选择 `手动选择`，使未匹配规则的非 CN 流量默认进入代理选择。
- `非标端口` 默认优先选择 `全球直连`。
- 上述两项均为个人长期实际使用习惯，属于有意偏离上游默认行为。

### 校验

- YAML 可正常解析。
- 策略组引用检查通过。
- 规则目标引用检查通过，无缺失策略组引用。
