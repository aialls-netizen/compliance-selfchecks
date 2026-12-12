# Amazon 商业责任险 COI 提交 — 自查清单 / Self-check

免费在线版（可勾选、可离线保存）：https://ops-shop.pages.dev/free-us-coi.html

共 50 项。逐项打勾，确认没有遗漏；这份清单不构成法律意见。

- [ ] 1. The 10 items at a glance
- [ ] 2. Item by item
- [ ] 2.1 Named insured matches the account legal entity exactly
- [ ] 2.2 Amazon named as additional insured, backed by a real endorsement
- [ ] 2.3 Limits at least USD 1,000,000 per occurrence and in the aggregate
- [ ] 2.4 Coverage form is commercial general, umbrella or excess, and includes products / products-completed operations
- [ ] 2.5 Occurrence basis
- [ ] 2.6 Deductible threshold shown on the certificate
- [ ] 2.7 No sunset clause
- [ ] 2.8 Notice of cancellation, modification and non-renewal to Amazon
- [ ] 2.9 Insurer financial rating
- [ ] 2.10 Certificate block: holder address, dates in force, policy number, signature
- [ ] 3. Secondary checks — do these too
- [ ] 4. Pre-upload gate
- [ ] Named insured matches the account legal entity exactly (2.1)
- [ ] Amazon named as additional insured with a real endorsement attached (2.2)
- [ ] At least USD 1,000,000 per occurrence and at least USD 1,000,000 aggregate (2.3)
- [ ] CGL, umbrella or excess, with products and completed operations included (2.4)
- [ ] Occurrence basis shown (2.5)
- [ ] Deductible stated and at or below the threshold in your notice (2.6)
- [ ] No sunset clause (2.7)
- [ ] Cancellation, modification and non-renewal notice to Amazon, with the required number of days (2.8)
- [ ] Insurer rating meets the requirement in your notice (2.9)
- [ ] Certificate holder, dates in force, policy number and signature all correct (2.10)
- [ ] All eight secondary checks in section 3 pass
- [ ] Every threshold and date in this checklist confirmed against your notice on the day you file
- [ ] 5. Post-upload log
- [ ] 6. If you find a problem after you have already uploaded
- [ ] 1. Delivery steps
- [ ] 2. Acceptance criteria
- [ ] 3. The 7-day support window
- [ ] 4. Out of scope — say this out loud
- [ ] 5. Using the register (`05-Certificate-Register-and-Renewal-Calendar.csv`)
- [ ] Value vocabulary
- [ ] Review rhythm
- [ ] 6. Customer sign-off
- [ ] 7. Known limits of this delivery
- [ ] D0 (publish day)
- [ ] `python -m ops storefront --opp OPP-20261110-411E74761D` → landing URL + 3 payment intents
- [ ] Open the landing page: price, 3 networks, exact amounts, payment notes, expiry all correct
- [ ] Confirm the package link returns 404 before payment (delivery is gated)
- [ ] `python -m ops watch` running
- [ ] Baseline recorded: revenue = 0 USDT, paid orders = 0
- [ ] D1–D6 (once a day, ≤10 minutes)
- [ ] `python -m ops status` — revenue, paid orders, pending outbox
- [ ] `python -m ops watch --once` — listener healthy, any new deposits
- [ ] If a payment landed: check the ledger row (amount, network, confirmations) and that the download link is live
- [ ] Have the operator's account connections been made for the forum/Reddit/Fiverr drafts? If not, record the channel as unavailable — that is not a failure of the experiment
- [ ] Stop conditions (evaluated on day 7 by the auditor)
- [ ] Measurement discipline

---

完整交付包（模板 / 台账 / 买家说明信）含价格与付款方式：https://ops-shop.pages.dev/us-coi.html
问题或定制字段：fcgedrfufxrz@outlook.com