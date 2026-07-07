<p align="center">
  <img src="https://img.shields.io/badge/Version-1.2.0-brightgreen.svg" alt="Version">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/Claude_Code-Plugin-purple.svg" alt="Claude Code Plugin">
  <img src="https://img.shields.io/badge/Patterns-6_Architectures-orange.svg" alt="6 Architecture Patterns">
  <img src="https://img.shields.io/badge/Mode-Agent_Teams-green.svg" alt="Agent Teams">
</p>

# Harness — Nhà máy Kiến trúc Đội cho Claude Code

[English](README.md) | **Tiếng Việt**

> **Harness là một nhà máy kiến trúc đội (team-architecture factory) cho Claude Code.** Chỉ cần nói **"xây dựng harness cho dự án này"** (tiếng Việt) hoặc **"build a harness for this project"** (tiếng Anh), plugin sẽ biến mô tả lĩnh vực của bạn thành một đội agent và các skill mà chúng dùng — chọn từ sáu mẫu kiến trúc đội dựng sẵn.

## Tổng quan

Harness tận dụng hệ thống agent team của Claude Code để phân rã các tác vụ phức tạp thành những đội agent chuyên biệt phối hợp với nhau. Chỉ cần nói "xây dựng harness cho dự án này", nó sẽ tự động sinh ra định nghĩa agent (`.claude/agents/`) và skill (`.claude/skills/`) phù hợp với lĩnh vực của bạn.

## Vị trí — Harness nằm ở đâu

Harness thuộc tầng **Meta-Factory** trong hệ sinh thái Claude Code — tầng *sinh ra* các harness khác chứ không phải bản thân là một harness. Ngách cụ thể của nó là **Nhà máy Kiến trúc Đội**: biến một câu mô tả lĩnh vực thành một đội agent (pipeline, fan-out/fan-in, expert pool, producer-reviewer, supervisor, hierarchical delegation) cùng các skill mà những agent đó sử dụng.

## Tính năng chính

- **Thiết kế Đội Agent** — 6 mẫu kiến trúc: Pipeline, Fan-out/Fan-in, Expert Pool, Producer-Reviewer, Supervisor và Hierarchical Delegation
- **Sinh Skill** — Tự động sinh skill theo Progressive Disclosure để quản lý context hiệu quả
- **Điều phối (Orchestration)** — Truyền dữ liệu giữa các agent, xử lý lỗi và giao thức phối hợp đội
- **Kiểm thử** — Xác minh trigger, chạy thử dry-run và so sánh có-skill với không-skill

## Quy trình

```
Giai đoạn 1: Phân tích Lĩnh vực
    ↓
Giai đoạn 2: Thiết kế Kiến trúc Đội (Agent Teams vs Subagents)
    ↓
Giai đoạn 3: Sinh Định nghĩa Agent (.claude/agents/)
    ↓
Giai đoạn 4: Sinh Skill (.claude/skills/)
    ↓
Giai đoạn 5: Tích hợp & Điều phối
    ↓
Giai đoạn 6: Kiểm thử & Đánh giá
```

## Cài đặt

### Qua Marketplace

#### Thêm marketplace
```shell
/plugin marketplace add missionchain-info/harness
```

#### Cài plugin
```shell
/plugin install harness@harness-marketplace
```

### Cài trực tiếp dưới dạng Global Skill

```shell
# Sao chép thư mục skills vào ~/.claude/skills/harness/
cp -r skills/harness ~/.claude/skills/harness
```

## Cấu trúc Plugin

```
harness/
├── .claude-plugin/
│   └── plugin.json                 # Manifest của plugin
├── skills/
│   └── harness/
│       ├── SKILL.md                # Định nghĩa skill chính (quy trình 6 giai đoạn)
│       └── references/
│           ├── agent-design-patterns.md   # 6 mẫu kiến trúc
│           ├── orchestrator-template.md   # Template orchestrator cho team/subagent
│           ├── team-examples.md           # Các cấu hình đội thực tế
│           ├── skill-writing-guide.md     # Hướng dẫn viết skill
│           ├── skill-testing-guide.md     # Phương pháp kiểm thử & đánh giá
│           └── qa-agent-guide.md          # Hướng dẫn tích hợp QA agent
└── README.md
```

## Cách dùng

Kích hoạt trong Claude Code bằng các câu như:

```
Xây dựng harness cho dự án này
Thiết kế một đội agent cho lĩnh vực này
Cấu hình harness
```

Các trigger tiếng Anh cũng hoạt động: `build a harness for this project`, `design an agent team`, `set up a harness`.

### Chế độ Thực thi

| Chế độ | Mô tả | Phù hợp cho |
|------|-------------|-----------------|
| **Agent Teams** (mặc định) | TeamCreate + SendMessage + TaskCreate | Từ 2 agent trở lên cần phối hợp |
| **Subagents** | Gọi trực tiếp công cụ Agent | Tác vụ đơn lẻ, không cần giao tiếp giữa các agent |

### Các Mẫu Kiến trúc

| Mẫu | Mô tả |
|---------|-------------|
| Pipeline | Tác vụ tuần tự phụ thuộc |
| Fan-out/Fan-in | Tác vụ độc lập song song |
| Expert Pool | Gọi chọn lọc theo ngữ cảnh |
| Producer-Reviewer | Sinh nội dung rồi review chất lượng |
| Supervisor | Agent trung tâm phân việc động |
| Hierarchical Delegation | Ủy thác đệ quy từ trên xuống |

## Đầu ra

Các file do Harness sinh ra:

```
your-project/
├── .claude/
│   ├── agents/          # Các file định nghĩa agent
│   │   ├── analyst.md
│   │   ├── builder.md
│   │   └── qa.md
│   └── skills/          # Các file skill
│       ├── analyze/
│       │   └── SKILL.md
│       └── build/
│           ├── SKILL.md
│           └── references/
```

## Tình huống sử dụng — Thử các Prompt này

Sau khi cài Harness, sao chép bất kỳ prompt nào dưới đây vào Claude Code:

**Nghiên cứu chuyên sâu**
```
Xây dựng harness cho nghiên cứu chuyên sâu. Tôi cần một đội agent điều tra
mọi chủ đề từ nhiều góc độ — tìm kiếm web, nguồn học thuật, cảm nhận cộng đồng
— rồi kiểm chứng chéo và tạo báo cáo tổng hợp.
```

**Phát triển Website**
```
Xây dựng harness cho phát triển website full-stack. Đội cần lo thiết kế,
frontend (React/Next.js), backend (API) và kiểm thử QA theo một pipeline
phối hợp từ wireframe đến triển khai.
```

**Đánh giá & Refactor Code**
```
Xây dựng harness cho đánh giá code toàn diện. Tôi muốn các agent song song
kiểm tra kiến trúc, lỗ hổng bảo mật, điểm nghẽn hiệu năng và phong cách code
— rồi gộp mọi phát hiện vào một báo cáo.
```

**Tài liệu Kỹ thuật**
```
Xây dựng harness sinh tài liệu API từ codebase này. Các agent cần phân tích
endpoint, viết mô tả, tạo ví dụ sử dụng và review độ đầy đủ.
```

**Thiết kế Data Pipeline**
```
Xây dựng harness để thiết kế data pipeline. Tôi cần các agent lo thiết kế
schema, logic ETL, quy tắc kiểm tra dữ liệu và thiết lập giám sát, ủy thác
các tác vụ con theo phân cấp.
```

**Chiến dịch Marketing**
```
Xây dựng harness để tạo chiến dịch marketing. Đội cần nghiên cứu thị trường
mục tiêu, viết nội dung quảng cáo, thiết kế ý tưởng hình ảnh và lập kế hoạch
test A/B kèm review chất lượng lặp lại.
```

## Yêu cầu

- [Bật Agent Teams](https://code.claude.com/docs/en/agent-teams): `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`

## Ghi công

Dự án này được duy trì bởi **Mission Chain (Thomas L.)**. Nó được điều chỉnh từ plugin mã nguồn mở **Harness** cho Claude Code, phát hành theo giấy phép Apache 2.0. Xem [LICENSE](LICENSE) để biết toàn văn giấy phép.

## Giấy phép

Apache 2.0
