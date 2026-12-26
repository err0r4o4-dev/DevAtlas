# DevAtlas

DevAtlas คือ Personal Software Engineering Knowledge Platform สำหรับเรียนรู้ ค้นคว้า ทดลอง เลือก technology stack และตรวจคุณภาพซอฟต์แวร์ ตั้งแต่ Computer Science และ Software Engineering พื้นฐานไปจนถึง Production โดยให้องค์ความรู้และ ecosystem เติบโตได้หลายภาษา Framework และแพลตฟอร์ม

## Objectives

- ค้นเนื้อหาที่ใช้ลงมือทำได้ พร้อมเวอร์ชัน ตัวอย่าง แหล่งอ้างอิงและวันที่ตรวจสอบ
- เชื่อมโยง Handbook, Technology Catalog, Roadmaps, Labs และงานจริงใน Project Workspace
- ช่วยตัดสินใจเรื่อง stack, compatibility, คุณภาพ และต้นทุนด้วยข้อมูลพร้อมที่มา
- รองรับเนื้อหาและเครื่องมือใหม่ผ่านโมเดลข้อมูลที่ขยายตาม ecosystem ได้

## Core Features

Handbook และ Knowledge Base สำหรับอ่านและดูแลเนื้อหา, Catalog และ Comparison สำหรับสำรวจเทคโนโลยี, Stack Builder และ Compatibility Checker สำหรับออกแบบ stack, Playground และ Labs สำหรับฝึก, Audit Center และ Workspaces สำหรับงานโปรเจกต์และ AI, Libraries สำหรับ reusable assets, Cloud Directory, Search และเครื่องมือบันทึกส่วนตัว รายชื่อและเกณฑ์ครบทั้ง 21 Modules กับ 29 หมวดอยู่ใน [PLANS.md](PLANS.md)

## Project Status

**Greenfield · Phase 0 — Documentation & Planning.** การสำรวจครั้งแรกพบโฟลเดอร์ว่าง จึงจัดทำเอกสารตั้งต้น ไม่มี Git metadata, โค้ดแอป, test suite, package manifest หรือ UI mockup ให้ตรวจใน Phase นี้ การเริ่ม Phase 1 ขึ้นกับ [G0](PLANS.md#decision-gates) และการอนุมัติจากผู้ใช้

## Technology Stack

ข้อเสนอเริ่มต้นคือ modular app ด้วย Next.js/TypeScript, Markdown และ structured metadata ฐานข้อมูลและ Search ขึ้นกับ deployment profile โดยเสนอ PostgreSQL/FTS สำหรับ hosted หรือ SQLite/FTS5 สำหรับ local ผู้ใช้ต้องอนุมัติ framework, content source, storage และ deployment profile ที่ G0 ทางเลือกและ trade-offs อยู่ใน [ARCHITECTURE.md](ARCHITECTURE.md#proposed-technology-stack)

## Architecture Overview

Web UI ติดต่อ application services ที่ตรวจ access policy ก่อนอ่านหรือแก้ไขข้อมูล แต่ละ domain มีเจ้าของข้อมูลและแชร์ versioned references ผ่าน interfaces Search ใช้ projections ที่สร้างใหม่ได้ ส่วน Playground และ AI ออกแบบด้วย execution/provider boundaries แยกจาก request path หลัก ดู [System Context](ARCHITECTURE.md#system-context) และ [Decision Gates](PLANS.md#decision-gates)

## Repository Structure

Phase 0 ใช้ไฟล์ที่ root ทั้งหมด ตารางนี้กำหนดหน้าที่ของแต่ละไฟล์

| File | Responsibility |
| --- | --- |
| `README.md` | ภาพรวม สถานะ และ developer entry point |
| [AGENTS.md](AGENTS.md) | คำสั่งกลางของ Coding Agents สำหรับ DevAtlas |
| [CLAUDE.md](CLAUDE.md) | Instructions และ context workflow เฉพาะ Claude Code |
| [PLANS.md](PLANS.md) | Requirements baseline, full scope, milestones และ gates |
| [DESIGN.md](DESIGN.md) | UX, navigation, screen specifications และ design system proposal |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Technical boundaries, data, deployment, trade-offs และ ADRs |
| [TODO.md](TODO.md) | รายการงาน สถานะ และ acceptance evidence ตาม Phase |
| [.env.example](.env.example) | Environment template สำหรับตัวแปรที่ยืนยันแล้ว |
| [.gitignore](.gitignore) | Ignore rules สำหรับ secrets และไฟล์เฉพาะเครื่องหรือ generated |

## Prerequisites

สำหรับ Phase 0 ใช้ Markdown viewer ที่รองรับ Mermaid สำหรับดูไดอะแกรม และ PowerShell 7 สำหรับคำสั่งตรวจไฟล์ที่ระบุใน [AGENTS.md](AGENTS.md#quality-gates) Runtime, package manager และ version policy สำหรับแอปรอผล G0

## Installation and Setup

เริ่มอ่านจาก Requirements Baseline และ Decision Gates จากนั้นตรวจ Architecture, UX และ TODO ตามลำดับ คำสั่งติดตั้งหรือรันแอปจะเพิ่มหลังสร้างและตรวจ bootstrap scripts ใน Phase 1

## Environment Variables

[.env.example](.env.example) มีคำอธิบายสำหรับ Phase 0 ซึ่งไม่มี required หรือ optional runtime variables ที่ยืนยันแล้ว หลังเลือก stack ให้เพิ่มเฉพาะชื่อตัวแปรที่แอปอ่านจริง แยกตาม responsibility และระบุ Required/Optional โดยเก็บค่าของ secrets ไว้นอก repository

## Development Workflow

เลือกงานตาม Phase และตรวจ dependency ใน [TODO.md](TODO.md) บันทึกการอนุมัติ stack และ architecture ใน ADRs ก่อน bootstrap เมื่อมี code ให้ตรวจ scripts, ใช้เกณฑ์รับงานตาม Phase และบันทึกหลักฐานใน tracker ก่อนปิดงาน

## Testing

Phase 0 ตรวจรูปแบบเอกสาร ลิงก์ Diagram, requirement coverage และ ignore/template configuration ตาม [Quality Gates](AGENTS.md#quality-gates) Test, lint และ build ของแอปจะเพิ่มเมื่อมี commands จริง ตรวจเส้นทางผู้ใช้และ regression ตาม [Verification Strategy](PLANS.md#verification-strategy)

## Deployment

Deployment target, operations owner, observability profile และ rollback policy รอการตัดสินใจตาม [Infrastructure and Deployment](ARCHITECTURE.md#infrastructure-and-deployment) และ G4 Phase 0 ไม่มี deployable artifact

## Documentation Index

- Product scope, requirements, milestones and gates — [PLANS.md](PLANS.md)
- User experience and visual system — [DESIGN.md](DESIGN.md)
- Data, contracts, integrations and ADRs — [ARCHITECTURE.md](ARCHITECTURE.md)
- Task progress and acceptance — [TODO.md](TODO.md)
- Agent workflow and local checks — [AGENTS.md](AGENTS.md), [CLAUDE.md](CLAUDE.md)
