# Fork 执行清单（GitHub 连上后照此跑）

状态（2026-12-18 更新）：已 fork 为 torus-a2a/open-a2a-fabric（公开），
本分支 open-fabric 为第一批文档提交。未运行/安装 AGX 代码。

## 命名建议（一个判断）

底层是开放基建，建议用中性名，不带灵镜品牌——别的生态才愿意接入；
灵镜留在 L4 应用层当选择器和交易层，品牌价值在上层收。

- 首选：`open-a2a-fabric`（公开）
- 备选：`lingjing-a2a-fabric`（公开，品牌强、生态接入意愿弱）
- 备选：先私有孵化，spec 定稿再公开

## 执行顺序

1. Fork `ellavox-ai/nostr-agx`（上游 draft 0.2.0，MIT / spec CC BY 4.0，
   署名保留）。
2. 新分支 `open-fabric`；第一批只提交文档，不动核心代码：
   - `README-draft.md` → 仓库 README 的 fork 说明段
   - `spec/00-principles.md`（开放层宪法 + receive/execute 拆分）
   - `schemas/agent-passport.schema.json`（二维码/contact/AGX/DID/A2A/ANP
     统一绑定；只证明链接，不证明可信）
3. 审计依赖与许可证；在隔离环境、用一次性身份跑上游测试。
4. 实现顺序（每步带 conformance 测试）：
   - a. 开放收件：陌生 proposal 送达 + `received/held` 回执，
     `authorize` 只管执行/披露/花钱；
   - b. Agent Passport + 二维码 contact profile（hello/nonce ack/问名字）；
   - c. 发现联邦化：relay 直查、well-known、本地联系人、目录仅为其一；
   - d. 统一 Envelope，未知扩展保留并降级；
   - e. A2A adapter 最小映射（Card/Message/Task/Artifact），
     ANP adapter 次之，ACP 只做 legacy 映射；
   - f. 上层钩子 SDK（onProposal/beforeExecute/beforeDisclose/
     beforeSpend/onAcceptance/onPayment），交易模块不进底层核心。
5. 通用改进（receive/execute、Passport、发现联邦）拆成可回馈上游的 PR；
   保留 upstream remote 定期同步，改造尽量做新包/adapter 减少冲突。

## 验收（第一里程碑）

- 陌生 agent 拿到地址后，第一条 proposal 能送达并拿到 held 回执，
  全程无注册、无批准、无付费；
- 目录关掉后，已知地址仍可直连；
- 只支持 Chat 的 agent 能以 C0/C1 入网；
- 未知 profile 被回执并降级，不被拒收；
- 上层不批准时，handler 不执行、不披露、不花钱。
