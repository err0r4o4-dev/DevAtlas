# DevAtlas Implementation Plan

DevAtlas เป็น Personal Software Engineering Knowledge Platform สำหรับค้นความรู้ ทดลอง ตัดสินใจเลือกเทคโนโลยี และตรวจคุณภาพโปรเจกต์ตั้งแต่พื้นฐานถึง Production แผนนี้ครอบคลุม Full Scope การแบ่ง Phase กำหนดลำดับส่งมอบ รายการงานและสถานะอยู่ใน [TODO.md](TODO.md)

## Requirements Baseline

| สถานะ | รายการ |
| --- | --- |
| Confirmed | ครอบคลุม 29 หัวข้อความรู้และ 21 Modules รองรับ Technology Ecosystem แยกตามภาษา พร้อมความสัมพันธ์ข้าม Module และมาตรฐานเนื้อหาที่ตรวจสอบย้อนหลังได้ |
| Confirmed | มี Documentation UI แบบ Responsive พร้อม Dark/Light Mode, Sidebar, Global Search พร้อม Shortcut, Syntax Highlighting, Reading Mode, Accessibility และ Playground |
| Confirmed | Phase 0 ส่งเอกสาร 9 ไฟล์ที่ root งาน implementation, dependency installation, cloud provisioning และการเปิด paid services อยู่นอก Phase นี้ |
| Assumption | ผู้ใช้หลักช่วงแรกคือเจ้าของพื้นที่คนเดียว ขอบเขต public access, sharing และ collaboration รอ Q01 |
| Assumption | เนื้อหาตัวอย่างนำร่องใช้หลาย ecosystem เพื่อทดสอบความเป็นกลาง รายชื่อภาษาและ locale รอ Q02/Q04 |
| Proposed | ส่ง vertical slice ของ Content → Catalog → Search ก่อนเพิ่ม personal state, execution และ AI ใช้ ADR ใน [ARCHITECTURE.md](ARCHITECTURE.md#architecture-decision-records) ตัดสินใจที่แต่ละ gate |
| Open | ดู [Open Questions](#open-questions) สำหรับคำถามที่ต้องตอบและ milestone ที่ได้รับผล |

### Knowledge Taxonomy

| กลุ่มจัดหมวดเสนอ | หัวข้อที่ยืนยันแล้ว |
| --- | --- |
| Foundations | Computer Science, Software Engineering, Software Architecture, System Design, Programming Languages |
| Product & Application | UI/UX Design, Frontend Development, Backend Development, Mobile Development, Desktop Development, Game Development |
| Data & Interfaces | Database Engineering, API Engineering, AI Engineering, Data Engineering, Embedded & IoT |
| Platform & Operations | DevOps Engineering, Cloud Engineering, Infrastructure & Deployment, Networking, Performance Engineering, Site Reliability Engineering, Configuration Management, Cost Management |
| Quality & Practice | Cybersecurity, Testing & QA, Developer Tools, Documentation, Project Management |

ภาษาหนึ่งเชื่อมกับ Frameworks, Libraries, Packages, SDKs, Runtimes, Package Managers, Standard Libraries และ Development Tools ได้ เทคโนโลยีเดียวเชื่อมได้หลายภาษา แผน Content Coverage จะระบุหัวข้อที่มีเนื้อหาตรวจแล้ว หัวข้อที่กำลังเขียน และช่องว่าง โดยให้ผู้ใช้ยืนยันเกณฑ์ขั้นต่ำก่อนประกาศ Full Release

### Non-functional Requirements

| มิติ | เกณฑ์รับงานที่เสนอ |
| --- | --- |
| Extensibility | เพิ่มหัวข้อ ภาษา ชนิดเทคโนโลยี และเวอร์ชันผ่านโมเดลกลาง ทดสอบสอง ecosystem ที่แตกต่างกัน พร้อม record ที่รองรับหลายภาษา |
| Integrity & provenance | ใช้ stable ID, revision และ reference ที่ตรวจย้อนหลังได้ แยก known/unknown/stale และแสดงแหล่งที่มากับวันที่ตรวจ |
| Accessibility | ใช้ WCAG 2.2 AA เป็นเป้าหมาย ตรวจ keyboard, screen reader, contrast, zoom และ reduced motion ตาม [DESIGN.md](DESIGN.md#accessibility) |
| Privacy & security | Authorize ทุก resource ที่เป็น private ตรวจการแยกสิทธิ์ของ Search, files, jobs และ logs ก่อนเปิดใช้ |
| Performance & reliability | เก็บ baseline ของ page navigation, search latency, job queue และ failed runs ด้วย dataset ที่มีขนาดระบุ กำหนด latency budget และ RPO/RTO ที่ G0/G4 ตาม Q06 |
| Operability & cost | Rebuild index และทดสอบ restore ได้ วัด queue, storage, egress และ token spend กำหนด budget, quota และ retention ก่อนเปิดบริการ |

### Requirement Tensions

| ประเด็น | แนวทางคลี่คลาย |
| --- | --- |
| ครอบคลุมหลายภาษาและแพลตฟอร์ม / ต้องดูแลข้อมูลให้ใหม่ | Taxonomy เปิดกว้าง แยก coverage ของบทความ Catalog และ runtime execution ระบุแหล่งอ้างอิง วันที่ และสถานะ stale |
| Personal workspace / การเข้าถึงผ่าน Global Search และ share | ขอบเขตการแชร์รอ Q01 ใช้ owner scope เป็นฐานออกแบบ และตรวจสิทธิ์ก่อน ranking, snippets และ result counts |
| Live demo และหลาย runtime / isolation และค่าใช้จ่าย | วาง browser tier และ server tier แยกกัน เปิดเฉพาะ runtime ที่ผ่าน G2 มีตัวอย่างผลลัพธ์สำหรับกรณี unavailable |
| Automation ใน AI / privacy และการอนุมัติผลข้างเคียง | Proposal, display และ apply ต้องมีขอบเขตชัดเจน กำหนด provider, retention และ actions ก่อน G3 |
| ข้อมูล compatibility และ free tier เปลี่ยนเร็ว / ผู้ใช้ต้องการคำตอบที่ใช้ตัดสินใจได้ | แสดง region, version, source และ freshness; เก็บ unknown/conflict แยกจาก compatible; ตรวจซ้ำก่อนตัดสินใจใช้ |

## Module Map

Dependency คือข้อมูลหรือบริการขั้นต่ำที่ Module ใช้ในช่วงส่งมอบ ดูงานตามรหัส Pxx ใน [TODO.md](TODO.md) และเจ้าของข้อมูลตาม domain ใน [ARCHITECTURE.md](ARCHITECTURE.md#module-boundaries)

| ID | Module | Phase | Dependency | ผลลัพธ์ที่รับได้ |
| --- | --- | --- | --- | --- |
| M01 | Engineering Handbook | P1 | M02 | อ่านหัวข้อแบบลำดับ มี cross-reference และ pin revision สำหรับลิงก์อ้างอิง |
| M02 | Knowledge Base & Content Management | P1 | Core foundation | เขียน ตรวจ preview เผยแพร่ archive และ restore ผ่าน revision พร้อมมาตรฐานเนื้อหา |
| M03 | Technology Catalog | P1 | Core foundation | Browse/filter ภาษาและ ecosystem ตามชนิด เวอร์ชัน แพลตฟอร์ม แหล่งที่มา และ freshness |
| M04 | Technology Comparison | P2 | M03 | เทียบเทคโนโลยีตามเกณฑ์และเวอร์ชัน แสดงที่มาและข้อมูลที่ขาด |
| M05 | Stack Builder | P2 | M03, M06 | เลือกและบันทึก stack snapshot ที่อ้าง version และตรวจ compatibility ได้ |
| M06 | Compatibility Checker | P2 | M03 | ประเมิน version และ platform constraints ด้วย fixture ครบ compatible, incompatible, unknown และ conflicting |
| M07 | Interactive Playground | P3 | M02, M03, G2 | รันตัวอย่างที่รองรับ แสดง output/exit state และยกเลิกได้ตามสิทธิ์ |
| M08 | Learning Roadmaps | P2 | M02 | เดินตาม prerequisite graph ที่ตรวจ cycle และตามลิงก์ไปยังเนื้อหาได้ |
| M09 | Tutorials & Practice Labs | P3 | M02, M07, M08, M21 | ทำ lab จาก tutorial revision ดูผลที่คาดหวังและบันทึก progress |
| M10 | Software Audit Center | P3 | M02, M03, M11 | รัน defensive quality checks ที่อนุญาต แสดง evidence, tool/rule version และ remediation |
| M11 | Project Workspace | P3 | M05, G1 | จัดเก็บโปรเจกต์ stack และ artifact ภายใต้ ownership พร้อม import validation |
| M12 | AI Engineering Workspace | P4 | M11, M13, M14, M15, G3 | เลือก context อย่างชัดเจน ตรวจผลลัพธ์และ cost ก่อนดำเนินการที่มีผลข้างเคียง |
| M13 | Prompt Library | P4 | M02 | ค้นหาและใช้ prompt ตาม version, tags และสิทธิ์ |
| M14 | Prompt Builder | P4 | M13 | เติมตัวแปร preview และ export prompt ที่ระบุ revision ได้ |
| M15 | Agent Instructions, Skills & MCP Catalog | P4 | M03, G3 | เรียกดู manifest พร้อม capability, permission, license และ trust metadata |
| M16 | Template Library | P4 | M02, M03, M11 | Preview เทมเพลต versioned แล้ว export หรือ import เข้า workspace โดยยืนยันการเขียนทับ |
| M17 | Code Snippet Library | P4 | M02, M03, M07 | ค้นหา snippet ตามภาษาและ revision คัดลอกหรือเปิดตัวอย่างที่รองรับใน Playground |
| M18 | Cloud & Free Tier Directory | P4 | M03 | Browse ตาม region, quota, billing caveats และ Last Verified Date |
| M19 | Bookmarks & Personal Notes | P2 | M02, M03, G1 | บันทึก bookmark/note แบบ private และเปิดกลับไปที่ entity หรือ revision |
| M20 | Global Search | P1 | M02, M03 | ค้นเอกสารและ Catalog ด้วย keyboard และ typed filters เพิ่ม domain ทีละ Phase โดยตรวจ policy |
| M21 | Settings & Learning Progress | P2 | M08, G1 | จัดการ preference และบันทึก progress ต่อ roadmap/revision โดยกันการนับซ้ำ |

## Phase 0

**Documentation and decision preparation.** ส่งไฟล์ที่ root ครบ 9 รายการ ตรวจความสอดคล้องของ requirement, milestones, module contracts, roadmap, design และ TODO ตรวจ Markdown, Diagram, secrets และคำสั่งที่มีจริง ส่ง Independent Review ตาม Global Agent Instructions เมื่อได้รับอนุญาต

Milestone M0 คือเอกสารพร้อมให้ผู้ใช้ตรวจ และบันทึกผล review แยกจากการอนุมัติ stack ที่ G0 สถานะงานอยู่ใน [TODO P0](TODO.md#p0)

## Phase 1

**Foundation and knowledge vertical slice.** หลัง G0 ตั้ง repo และ scripts ตาม stack ที่อนุมัติ กำหนด deployment profile ที่เลือก ออกแบบ schema และ revision จากนั้นส่ง M02 → M01/M03 → M20 ด้วย fixture ที่มี Markdown, code, image, table, diagram และ interactive example แบบที่ยังดู expected output ได้

Milestone M1 ผ่านเมื่อผู้ใช้ค้นและเปิดเอกสาร versioned จากผล Search ไปถึง Catalog ที่เกี่ยวข้องได้ และ index สามารถ rebuild ด้วยผลที่ตรวจสอบได้ ตรวจ unit, schema/renderer, API และ keyboard flow งดเปิด private surfaces จนผ่าน G1 งานอยู่ใน [TODO P1](TODO.md#p1)

## Phase 2

**Decision tools and personal learning.** สร้าง M04/M06 → M05, สร้าง M08 → M21 และ M19 หลัง G1 ขยาย M20 ให้รองรับประเภทข้อมูลใหม่โดยยืนยัน privacy ทุก entry point

Milestone M2 ผ่านเมื่อผู้ใช้เปรียบเทียบและบันทึก stack, ตรวจกรณี unknown/conflict, เดิน roadmap, เก็บ note และกลับมาเห็น progress/revision เดิม โดยทดสอบตัวตนและ ownership ด้วยข้อมูลทดสอบแยกกัน งานอยู่ใน [TODO P2](TODO.md#p2)

## Phase 3

**Execution and project quality.** พัฒนา M11 หลัง G1 และกำหนด artifact lifecycle ทำ M07 หลัง G2 จากนั้นเชื่อม M09 กับ M08/M21 และ M10 กับ workspace evidence เริ่มจาก runtime allowlist และ defensive static checks กับ fixture ที่ผู้ใช้มีสิทธิ์

Milestone M3 ผ่านเมื่อ run และ cancel ได้ แสดง validation, timeout และ quota states มี terminal state เดียวต่อ job เก็บ evidence ที่อ้าง tool/version และ workspace scope ได้ และผ่าน isolation checks ก่อน enabling execution งานอยู่ใน [TODO P3](TODO.md#p3)

## Phase 4

**AI workspace and reusable assets.** ทำ M13 → M14 และ M15 ก่อน M12 ทำ M16, M17 และ M18 ควบคู่ในส่วนที่ dependency พร้อม เปิด provider/tool integration ตามสิทธิ์ที่ G3 อนุมัติ และเพิ่ม search projections ที่ได้รับอนุญาต

Milestone M4 ผ่านเมื่อ prompt/template/snippet และ catalog เปิดได้พร้อม revision/provenance; Cloud Directory แสดง freshness; AI workspace ให้ preview payload และตัวเลือกยืนยัน action กับ mock provider ใน local checks การ verify provider จริงต้องมีอนุมัติแยกและผลลัพธ์ที่ตรวจสอบได้ งานอยู่ใน [TODO P4](TODO.md#p4)

## Phase 5

**Full release readiness.** สรุป coverage ทั้ง 29 topics, 21 Modules และ ecosystem categories ตามเกณฑ์ที่อนุมัติ ทำ performance baseline, accessibility checks, backup/restore drill, retention/export, observability และ cost review เตรียม release evidence และ rollout/rollback runbook ก่อนขออนุมัติ G4 บันทึกช่องว่างพร้อม owner และสถานะ gate

Milestone M5 ผ่านเมื่อหลักฐานครบตาม G4 มี release runbook และ rollback ที่ทดสอบในขอบเขตที่ได้รับอนุญาต พร้อมแผนดูแลข้อมูล stale งานอยู่ใน [TODO P5](TODO.md#p5)

## Decision Gates

| Gate | ก่อน | หลักฐานที่ต้องมี | ถ้ายังไม่ผ่าน |
| --- | --- | --- | --- |
| G0 | P1 implementation | ผู้ใช้รีวิวเอกสารและอนุมัติ ADR-001 ถึง ADR-003 สำหรับ stack, storage/content และ deployment profile ระยะแรก พร้อมตกลง bootstrap scope และแผน Git setup หากต้องใช้ | คงสถานะ Phase 0 |
| G1 | เปิด private data/write/import | อนุมัติ Q01 และ ADR-006 มี policy matrix, ownership checks, session/access model และ backup/export expectation | ปิด personal endpoints และค้นเฉพาะข้อมูลที่ได้รับอนุญาต |
| G2 | เปิด execution/lab runtime | อนุมัติ ADR-004 มี threat model, allowlist, egress/limits, cancellation, data retention และ independent verification ของขอบเขต sandbox | ใช้ code พร้อม expected output ที่บันทึกไว้ |
| G3 | เปิด AI provider หรือ tool execution | อนุมัติ ADR-005 มี provider, data policy, action scopes, spending limits และ positive/negative permission checks; ขอ authorization แยกก่อนเรียกบริการหรือทำ external action | ใช้ offline Library, preview และ mock provider |
| G4 | Full Release | ผ่าน module acceptance, coverage, auth/isolation, restore drill, accessibility, performance/cost budgets และอนุมัติ release target/version/rollback | คงสถานะ pre-release และ track evidence gaps |

งาน implementation เดินตามลำดับ gate ที่เกี่ยวข้อง งานที่ไม่ต้องใช้ integration ภายนอกพัฒนาและทดสอบใน local หลัง G0 ได้ตามขอบเขตที่อนุมัติ

## Verification Strategy

| ชั้น | หลักฐานต่อ Phase |
| --- | --- |
| Targeted | Unit สำหรับ version, graph, validation, ownership และ transition; fixture/evidence สำหรับเนื้อหาและเครื่องมือ |
| Impacted | Integration สำหรับ revisions, index, cross-module references, auth policy และ artifact/job lifecycle; E2E สำหรับ primary flows |
| Build & lint | ใช้ scripts จริงที่ระบุเมื่อ bootstrap และเก็บ exit codes ทุกครั้ง Phase 0 ตรวจเอกสารและ config เท่านั้น |
| Runtime safety | Positive/negative authorization, scope isolation, quota, cancellation, idempotency, migration rollback และ restore ตามความเสี่ยง พร้อม independent review ที่ได้รับอนุญาต |
| UI | ตรวจ 360px, 390px, 1280px, zoom, keyboard, screen reader, reduced motion และ async states บันทึก viewport/browser และ device หรือ emulation |
| Diff & decisions | ตรวจ scoped diff, secrets และเชื่อม evidence กับ Task ID, milestone, ADR และ gate รายงาน PASS, FAIL, BLOCKED หรือ NOT APPLICABLE |

## Risks and Mitigation

| ความเสี่ยง | วิธีจัดการ | ตรวจที่ |
| --- | --- | --- |
| Scope ขยายเกินกำลัง editorial | Coverage matrix, taxonomy, template, cadence และเจ้าของแต่ละหมวด | G0, G4 |
| Data หลุดผ่าน search, logs, previews หรือ exports | Shared policy, minimal projections, redaction และ boundary tests | G1, G4 |
| Sandbox escape หรือ resource exhaustion | แยก execution boundary, deny egress ตามค่าเริ่มต้น, quotas และ kill switch | G2 |
| ข้อมูล versions/licensing/free tier หมดอายุ | Verified date, source และ freshness policy, mark unknown/conflict | M1–M5 |
| Prompt injection และค่าใช้จ่าย provider | Context selection, least-privilege tools, approval, budgets และ mock tests | G3 |
| Platform lock-in และ restore ยาก | Portable content export, storage adapters ที่มีเหตุผล และ restore drill | G0, G4 |

## Open Questions

| ID | คำถาม | ตัดสินใจก่อน |
| --- | --- | --- |
| Q01 | ใช้ local-only หรือ hosted และเปิด public/shared access ระดับใด ใครแก้ไข/เผยแพร่ได้ ต้อง export/delete อะไรบ้าง | G0 สำหรับ deployment profile, G1 สำหรับ access model |
| Q02 | ภาษา UI/เนื้อหาและ corpus สำหรับทดสอบ Thai/English/code search คืออะไร พร้อม fallback locale แบบใด | G0 |
| Q03 | ใครเขียนเนื้อหาและ review ความถูกต้อง ใช้ Git, CMS ในแอป หรือ import workflow และมี license policy ใด | G0 |
| Q04 | Ecosystem ชุดนำร่องและ coverage ขั้นต่ำต่อหมวดคืออะไร ต้องรัน runtime ใดและรองรับ dependency ระดับใด | G0 สำหรับ pilot, G2 สำหรับ runtime, G4 สำหรับ coverage |
| Q05 | ขอบเขต project import, AI provider, retention, audience, allowed tools และงบ AI ต่อรอบคืออะไร | G1 สำหรับ import, G3 สำหรับ AI |
| Q06 | Hosting target, ค่าใช้จ่ายรายเดือน, corpus/traffic, latency, retention, RPO/RTO และ quota ที่ยอมรับได้เท่าไร | G0 สำหรับ assumptions, G4 สำหรับ targets |
| Q07 | Mint Green, typography และ navigation proposal ผ่านหรือควรปรับจาก reference ที่จะส่งเพิ่ม | G0 ก่อนเริ่ม UI slice |
