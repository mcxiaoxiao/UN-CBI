# CIFAL Bangkok 初面纪要

**机构**：CDC Learning（曼谷）· Unit 1
**项目**：教育部中外人文交流中心「高层次国际组织实习项目」
**岗位**：UNITAR CIFAL Bangkok — Training Digital Application Development（培训数字化应用开发）
**形式**：线上面试（英文为主，收尾中文）
**结论**：初面通过，待终面；需按模板改简历，**下周二 18:00 前**提交。

---

## 一、整体收获（面试官反馈 + 流程信息）

1. **简历会帮忙改**：面试官明确会协助修改简历，并通过微信发来一份国际组织通用简历模板（已存入仓库 `application/templates/`，优化版简历已按该模板重排）。
2. **招聘流程**：初面 → 终面 → 通过后办理**实习签证** → 到岗实习。初面结果与简历会先报送组织。
3. **签证时间线**：泰国免签仅限旅游，实习需专门签证；**最快 2 月中旬、最慢 2 月底**出签。
4. **实习时间**：须在**春季学期前**完成，**不能推迟到暑假**。
5. **材料节点**：按模板修改后的新简历，**下周二 18:00 前**提交。

---

## 二、问答精简纪要

> 每题保留：面试官问题 → 回答核心要点（中）→ EN 一句话摘要。

### 开场 Opening
- **Q**：Can you hear me? 自我介绍 + 为何申请。
- **要点**：确认音频、感谢机会；说明自己是全栈开发、技术团队负责人、研究员；三个月前到曼谷很喜欢这座城市；认同 CDC Learning / UNITAR「授人以渔」、提升亚洲政府数字治理能力的使命；简历三项经历与 JD 完全匹配。
- **EN**：Full-stack dev / tech lead / researcher; loved Bangkok on a visit 3 months ago; resonated with the "teach a man to fish" mission; three CV experiences match all JD requirements.

### Q1 为何申请实习 / Beyond technical expertise
- **Q**：已有全栈、技术负责人、研究经历，为何想做实习？技术之外能贡献什么？
- **要点**：喜欢曼谷；认同机构通过培训/研究/创新学习弥合知识技能差距、提升亚洲政府数字治理的使命；个人使命是「让世界更美好」，以工程师身份搭建稳健系统实现；机构关注智慧社区、水/能源/食品基础设施、技术政策与社会、可持续性，与自身背景吻合；对简历与 JD 三项要求完全对齐感到惊喜。
- **EN**：Mission of bridging knowledge gaps via training & research resonated; personal mission is to build robust systems that improve lives; org focus areas match my background; pleased that CV matched all three JD requirements.

### Q2 需求不清时的协作
- **Q**：同事说「需要更好的培训管理数字系统」但说不清需求，怎么协作澄清？
- **要点**：举漠河项目（2023 疫情期间）——与当地官员、社区网格员直接对接；对方原用纸质表格 + Excel，对新系统紧张；不直接教「该怎么做」，而是请他们演示日常工作流，一起讨论哪些改变能让工作更轻松；心得：先理解现状，再找功能切入点，不强行改变别人工作方式。
- **EN**：Mohe project — sat with officials & grid workers using paper/Excel; walked through their daily work and discussed what would help; lesson: understand current workflow first, then find where a feature helps.

### Q3 四周交付平台的优先级
- **Q**：4 周内做培训注册/考勤/学习资料/反馈的简单平台，如何排优先级、组织工作？
- **要点**：优先级驱动开发（Slack/飞书列待办，标 P0/P1/P2）；举互寻岛小程序——签到次日要用 → P0，反馈/文档/支持 → P1/P2，非紧急 → P3；作为技术负责人用公共仓库 + Markdown 写 CI/CD 与 DevOps 流程，全员可读写、提 issue/PR，自己每天约 3 次 review 合入 main；**P0 定义**：安全漏洞、leader 指定、影响交付的才是 P0，若全标 P0 就失去意义；**0→1 规划**（纠偏后）：第 1 周学新技术栈、第 2 周排优先级、第 3 周做最小 demo、第 4 周推上线、次月完善 CI/CD；成果：2 个月上线，推广到杭州 5 所高校（含浙大、浙工大），匹配 100+ 教师、1000+ 学生。
- **EN**：Priority-oriented dev (P0/P1/P2); Huxun mini-program as example; public repo + Markdown CI/CD, review ~3×/day; 0→1 plan week-by-week; launched in 2 months to 5 Hangzhou universities, 100+ teachers / 1000+ students.

### Q4 跨背景同事分歧的处理
- **Q**：你做过技术决策，若不同专业/文化背景的同事反对你的方案怎么办？
- **要点**：举 IJCAI 国际会议——听众里网络安全方向的人质疑我幻灯片观点，先倾听、发现是误解，用基础英语清晰解释到对方认同；团队内例子：互寻岛高中同学在登录/配置设计上与我分歧；解法是明确最终拍板人（CEO/leader），避免僵持；原则——大家目标一致（交付好产品），规则大于输赢，先倾听交换观点，仍不一致时一人拍板、拍板后全员全力执行；拍板者需站在对方立场、收集足够信息、重视专业开发者意见，并与结果共担责任。
- **EN**：At IJCAI, listened to a cybersecurity questioner, clarified a misunderstanding in plain English; with a teammate, clarify who makes the final call; shared goal = good product, rules > winning; decider takes responsibility.

### Q5 多年 Excel 脏数据的清洗
- **Q**：参与者记录分散在多年 Excel 里，不完整、重复、格式不一，怎么整理清洗管理？
- **要点**：本科数据科学与大数据技术，处理过更大量级数据；流程 Excel → CSV → Python 统一列名、清洗、去重、补缺；可训练模型归类/编目；联系各数据提供方确认字段含义、整合成大表；大数据量用 Spark/Hive；可进一步可视化；强调这是数据科学基本能力，有信心胜任。
- **EN**：Convert Excel→CSV, clean/dedup/fill gaps with Python; contact sources to confirm field semantics; Spark/Hive at scale; add visualisation; confident in this core DS skill.

### Q6 隐私/安全问题的上报与解决
- **Q**：有网络安全背景，若发现参与者信息存储有潜在隐私/安全问题，如何上报并在不干扰日常工作前提下提方案？
- **要点**：从 CI/CD 视角——至少生产 + 测试两台服务器，先在测试服做 CI/CD 与充分测试再推生产；标 P0、通知功能负责人、评估影响、解决；用户数据先查服务器日志确认无异常输出，若已发生问题上报 leader，未发生则导出日志留档。
- **EN**：Keep prod + test servers; test fully before pushing to prod; label P0, notify owner, assess impact, fix; review server logs, report to leader if leakage occurred.

### Q7 数据管理重复工作的接受度
- **Q**：除了开发，还要做培训数据管理（清洗、数据库维护、可视化、报表），接受度如何？怎么做？
- **要点**：明确 comfortable，具备全部所需技能；承认数据清洗/库维护枯燥重复、有时看似无意义，但实用有价值，同事每天都在做，自己能胜任；能从数据海洋挖价值，觉得有趣；态度——既然是本职就必须做好。
- **EN**：Very comfortable with all listed skills; repetitive but practical and valuable; find insight in data; since it's my job, I must do it well.

### 收尾 Closing
- **你的反问**：如果通过，大概何时到岗？寒假还是暑假可以？
- **面试官答**：见上方「整体收获」——还有终面；实习签证 2 月中–2 月底；实习须春季前完成，不能推暑假；简历按模板改，下周二 18:00 前交。

---

## 三、行动项 / Action Items

1. ✅ 按模板修改并精简简历（2 页内，已存入仓库 `application/`，桌面同步打印版）。
2. ⏳ 补全简历中【】占位项（预计毕业时间、GPA 满分、课程、用户数、平台上线状态等），**下周二 18:00 前**提交。
3. 🔄 已进入终面，准备中：见 [终面准备](cifal-bangkok-final-round-prep.md)。
4. ⏳ 若通过终面，尽早启动实习签证（目标 2 月中–2 月底出签）。
5. ⏳ 确认实习可在春季学期前完成（不推迟到暑假）。
