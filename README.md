# UN-CBI

## 前情提要

本仓库整理的是申请 **UNITAR CIFAL Bangkok「培训数字化应用开发」（Training Digital Application Development）实习** 的申请材料与面试准备。

该岗位通过 **教育部中外人文交流中心「高层次国际组织实习项目」** 推荐，由 CDC Learning（曼谷）Unit 1 进行初面与终面，关注培训场景下的数字化工具建设——包括在线学习平台、培训注册与资源管理、技术文档和用户支持等。

仓库收录了英文简历、英文求职信、作品集、雅思学术类成绩证明，以及面试准备手册和初面纪要，便于集中查看申请思路、项目经历、面试过程与材料迭代。

> ⚠️ 隐私提示：新版英文简历为**提交版**，含真实姓名与联系方式；若仓库保持公开，请注意个人信息暴露风险，必要时将仓库设为 Private。其余历史材料中的敏感信息已做脱敏处理。

## 申请流程

1. **推荐报名**：通过教育部中外人文交流中心「高层次国际组织实习项目」提交材料。
2. **初面**：CDC Learning（曼谷）Unit 1 线上面试（英文为主），考察技术匹配度与跨文化协作能力。
3. **简历修改**：初面通过后，按面试官发来的国际组织通用简历模板修改简历，限期提交。
4. **终面**：已进入终面（实习单位 CIFAL Bangkok 主导，英文为主）；准备材料见 [interview/cifal-bangkok-final-round-prep.md](interview/cifal-bangkok-final-round-prep.md)。
5. **实习签证**：终面通过后办理泰国实习签证（免签仅限旅游，实习需专门签证），预计 **2 月中旬–2 月底** 出签。
6. **到岗实习**：须在**春季学期前**完成，不接受推迟到暑假。

详细初面记录见 [interview/cifal-bangkok-first-round-debrief.md](interview/cifal-bangkok-first-round-debrief.md)。

## 目录结构

```text
UN-CBI/
├── application/
│   ├── CV_EN_UNITAR_Digital_Application_Development.docx   ← 优化版英文简历（2 页，含【】待补项）
│   ├── CV_EN_UNITAR_Digital_Application_Development.pdf    ← 简历打印版
│   ├── Cover_Letter_EN_UNITAR.docx
│   ├── Portfolio_作品集.pdf
│   ├── IELTS_Academic_成绩证明.pdf
│   └── templates/
│       └── UN_CV_Template_Sample.docx                      ← 面试官发来的国际组织通用简历模板
├── interview/
│   ├── cifal-bangkok-interview-prep.md                     ← 初面准备手册（押题 + 中英快答）
│   ├── cifal-bangkok-first-round-debrief.md                ← 初面纪要（精简版 + 流程/签证时间线）
│   ├── cifal-bangkok-final-round-prep.md                   ← 终面准备（初面精简 + ⭐终面重点）
│   └── CIFAL_Bangkok_终面准备.pdf                          ← 打印版 A4 9 页（简洁排版，⭐ 高亮，重点加粗）
└── README.md
```

## application/

### 英文简历（优化版）

`CV_EN_UNITAR_Digital_Application_Development.docx`（附 PDF 打印版）

按面试官提供的国际组织通用简历模板重排，**控制在 2 页内**，Times New Roman、版块标题全大写下划线加粗、项目名加粗、地点右对齐、日期斜体。相对旧版的主要优化：

- **教育背景**：补充预计毕业时间、GPA 满分、研究方向与相关课程（待核实项以【】标出）；
- **非技术胜任力**：在项目经历中融入沟通（与非技术人员/政府对接）、团队协作、主动性、资源受限下的适应力、知识交接与系统可维护性、英文沟通与跨文化经历；
- **互寻岛作为重点项目**：补充团队规模（4 人）、推广成果（杭州 5+ 高校、100+ 教师、1000+ 学生）、交付周期、文档交接与维护，删除"直接相关"式自评句；
- **FrontPost**：补充平台上线状态、双语支持、用户数据与自动化效果（待补）、知识交接文档，社会价值单列并核实机制；
- **齐齐哈尔 / 国家电网 / 漠河**：强化数据库设计、数据校验、可视化、知识检索（question-answering）与按时交付；统一"参与开发"表述避免夸大职责；
- **开源贡献**：精简为 chatLib、bookdata-visual、LLMAPI Gateway 三项，chatLib 重写为知识检索定位；
- **论文**：板块改名 SELECTED PUBLICATIONS，保留两篇 Text-to-SQL 研究，每篇附一条核心贡献；
- **技能**：重组为 Languages / Development / Data / Cloud & DevOps / Interests，补充 Excel、Power BI/Tableau、Pandas/NumPy、API 文档、UAT、数据隐私与访问控制（待核实项以【】标出）。

简历中所有 **【】** 为需申请者补充/核实的内容，已在文档中标红加粗，提交前请逐一填实。

### 简历模板

`application/templates/UN_CV_Template_Sample.docx`

面试官通过微信发来的国际组织通用简历模板（含格式规范与优秀范本），优化版简历即参照此模板排版。

### 英文求职信

`Cover_Letter_EN_UNITAR.docx` — 与简历配套的英文求职信。

### 作品集

`Portfolio_作品集.pdf` — 四页英文作品集（FrontPost、互寻岛、开源与研究、会议海报）。

### 雅思成绩证明

`IELTS_Academic_成绩证明.pdf` — 雅思学术类成绩证明，敏感信息已遮盖。

## interview/

### 面试准备手册

`cifal-bangkok-interview-prep.md` — 针对初面的准备手册：面试形式判断、经验贴共识、押题总表、A/B 类问题中英对照快答、CIFAL 与岗位背景速查、反问环节与面试当天速记卡。

### 初面纪要

`cifal-bangkok-first-round-debrief.md` — 初面通过后的精简纪要，含问答要点（中英）、面试官反馈、招聘流程与实习签证时间线（2 月中–2 月底出签、春季前完成、不推暑假）、以及下周二 18:00 前提交简历的行动项。

### 终面手册

`cifal-bangkok-final-round-prep.md` — 终面准备（完整精简版）：已确认面试信息（12/22 17:00、Zoom 约 40 分钟、两人同场、Director + 项目负责人）、机构与岗位速查、答题规则与故事库、初面 A/B/C 类题简版、⭐ 12 道终面重点题（中英对照）、到岗与签证口径、当天清单、面试前确认事项。

## 脱敏说明

- 历史材料中的姓名、手机号、邮箱、证件号码等已替换为占位或遮盖；
- 新版英文简历为提交版，保留真实姓名与联系方式（见上方隐私提示）；
- 雅思成绩单、作品集使用 redaction 方式遮盖并重建；
- 面试手册中的腾讯会议号、会议链接及个人姓名已删除或替换；终面 Zoom 链接与密码不入库。
