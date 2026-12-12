# 欧盟 PID 产品标识符申报 — 自查清单 / Self-check

免费在线版（可勾选、可离线保存）：https://ops-shop.pages.dev/free-eu-pid.html

共 32 项。逐项打勾，确认没有遗漏；这份清单不构成法律意见。

- [ ] A. 字段级（【自动】= 导入校验工具即可）
- [ ] 【自动】M-PID 非空，仅字母/数字/连字符；
- [ ] 【自动】NS-PID 非空（**没有例外码**——工厂必须分配）；
- [ ] 【自动】S-PID：有 GTIN 则填且校验位正确；无 GTIN 则留空 + `Y081`；
- [ ] 【自动】同平台内 M-PID 无重复、同变体键 NS-PID 一致；
- [ ] M-PID 来源正确：
- [ ] 没有拿**订单号/运单号**当 M-PID；【人工】
- [ ] 没有拿**批次号/单件码**冒用型号级编码（构成违规）；【人工】
- [ ] 每个申报项（同税则号+品名+原产地的一组）**逐变体**都有三字段；
- [ ] 同一代码用在 C127 和 C128 两个字段时，**值完全相同**（允许：厂商拿 S-PID 当 NS-PID、平台拿 S-PID 当 M-PID，但两栏都要报）；
- [ ] 捆绑品（一申报项多商品）：**仅当所有成员都没有 S-PID** 才用 Y081；
- [ ] 申报场景代码正确：F48（IOSS）/ F49（特殊安排）/ F53（标准程序）时才需 PID 字段（H1/H6/H7）；
- [ ] 与承运人/报关行确认过他们接收数据的格式（API 字段名 vs 后台粘贴）。
- [ ] C. 容差与特殊品类（有则用，无则勿用）
- [ ] 农产品未加工/易腐品（品目章 1-15）、部分手工艺品、艺术古董（9701-9706）：海关可接受占位文本 `M-PID` / `NS-PID`（清单非穷尽，与报关行确认）；
- [ ] 医疗器械：UDI-DI 可作 S-PID；药品：产品码（AI 01）可作 S-PID；
- [ ] 二手/定制商品：**无容差**，用底层原始产品的标识符。
- [ ] 本批映射表版本（`checked_date`）与校验工具导出的 0 错误截图存档；
- [ ] 工厂回复邮件存档（NS-PID 来源证明）；
- [ ] 与报关行的字段格式确认记录。
- [ ] 常见致命错误 TOP 5（来自 EC 指引 8.4/8.8 与物流商实操）
- [ ] 1. Files included
- [ ] `offer.md` — 卖点、价格、边界、退款政策
- [ ] `pid_validator.html` — 离线校验工具（浏览器打开即用，不联网）
- [ ] `pid_mapping_template.csv` — 映射表骨架（含 3 行示例）
- [ ] `factory_outreach_template.md` — 工厂采集邮件模板（中英双语）
- [ ] `declaration_checklist.md` — 申报前自检清单（字段级/申报单级/容差/留痕）
- [ ] `erp_field_mapping.md` — ERP/API 字段映射（C127/C128/C129/Y081、F48/F49/F53）
- [ ] `troubleshooting.md` — 扣关/退单/校验失败排查表
- [ ] `delivery_checklist.md` — 本文件
- [ ] 2. Acceptance steps (within 48 hours)
- [ ] 3. What this package does NOT include

---

完整交付包（模板 / 台账 / 买家说明信）含价格与付款方式：https://ops-shop.pages.dev/eu-pid.html
问题或定制字段：fcgedrfufxrz@outlook.com