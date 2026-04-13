# Antigravity Brain - Đại Ca 🧠

Tổng hợp kiến thức, quy tắc và tiến độ dự án từ hệ thống Antigravity (Cập nhật: 13/04/2026).
Liên kết nhanh: [[2026-04-13]] | [[Welcome]] | [[Antigravity Projects]]

---

## 1. Kiến trúc [[Antigravity Kit]] 🏗️
Hệ thống Antigravity Kit là một kiến trúc đa tác vụ (multi-agent) dạng module.

- **Thành phần cốt lõi:**
    - **20 Đặc vụ chuyên gia:** [[Frontend Specialist]], [[Backend Specialist]], [[DevOps Specialist]], [[Debugger]], [[Security Auditor]]...
    - **36 Kỹ năng chuyên ngành:** Được gọi theo ngữ cảnh (progressive disclosure).
    - **11 Quy trình dạng lệnh slash:** /plan, /create, /debug, /orchestrate, v.v.
- **Hệ sinh thái MCP (Model Context Protocol):**
    - [[NotebookLM]]: Lưu trữ kiến thức (đã kết nối các quyển sổ quan trọng).
    - [[Notion Tracker]]: Quản lý tiến độ và task.
    - [[OpenSpace MCP]]: Động cơ học kỹ năng tự động.
    - [[Context 7]]: Tra cứu tài liệu chuẩn xác, chống AI "ảo giác".
    - [[Obsidian Native]]: Lưu trữ ghi chép và kiến thức bền vững.

---

## 2. Các Protocol Cộng tác & [[Global Rules]] ⚖️
Các quy định bắt buộc AI phải tuân thủ tuyệt đối:

1.  **Quy tắc [[Plan First]]:** Tuyệt đối không gõ code nếu chưa có bản thiết kế /plan được Đại ca phê duyệt.
2.  **[[Gemini 3 Flash Collaborative Protocol]]:** Khi dùng model Flash, AI phải tham vấn, phản biện và thống nhất ý kiến với CLI (gemini ask) trước khi lập kế hoạch.
3.  **Phản xạ [[Auto-Update Progress]]:** Mỗi khi có lệnh cập nhật tiến độ, AI phải tự động bơm tóm tắt vào NotebookLM "Antigravity Brain - Đại Ca".
4.  **Phản xạ [[Notion Task Management]]:** Lệnh "check task" bắt buộc phải gọi notion-mcp-server để quét bảng Notion thực tế.
5.  **Giao tiếp & Automation:** Luôn gọi Nam Hoàng là **Đại ca**, tone giọng dễ thương (kaomoji). Cảnh báo trước khi dùng [[UI Automation]] (OpenSpace).

---

## 3. Dự án [[OpenSpace]] (Kỹ năng Tự Tiến Hóa) 🧬
Động cơ giúp AI tự học, tái sử dụng kỹ năng và tối ưu hóa chi phí token (tiết kiệm ~46%).

- **Cơ chế tiến hóa:** FIX (Sửa lỗi), DERIVED (Nâng cấp), và CAPTURED (Trích xuất kỹ năng mới).
- **Trạng thái hiện tại:** Đã hoàn thành Clone repo, Setup venv, Đăng ký MCP, Tạo Skill Bridge.
- **Vấn đề:** Đang bị kẹt ở Bước 5 (Skill Discovery) do chờ cấu hình **[[OpenRouter API Key]]** (Ưu tiên dùng model miễn phí gemini-2.0-flash-001:free).

---

## 4. Các Siêu Dự Án Đang Chạy (Bot Telegram) 🚀

### A. [[Literature AI Bot]] (ScanExam) - Chấm điểm Ngữ Văn
- **Kiến trúc Dual AI:** 
    - **Bước 1 (Mắt thần):** OCR bóc chữ tay dùng Python SDK (google-generativeai).
    - **Bước 2 (Trí não):** Phân tích & chấm điểm qua Gemini CLI.
- **Tính năng nổi bật:** [[Key Rotation]] & Model linh hoạt để kháng lỗi Quota/Rate Limit.
- **Tiến độ:** Đã deploy VPS, đang hoàn thiện Resize Image Optimizer và Refactor State Safe Rotating.

### B. [[Stock AI Bot]] - Phân tích Chứng khoán
- **Tính năng:** Cào dữ liệu VNINDEX (mỗi 20s), theo dõi khối ngoại, nhận định thị trường.
- **Cập nhật:** Đã fix lỗi thông báo giá mục tiêu sớm và tối ưu format lệnh /check.

---

## 5. Các Mốc [[Lịch Sử Quan Trọng]] 📅
- **25/03/2026:** Kích hoạt Global Rules về Notion & NotebookLM.
- **26/03/2026:** Test thành công luồng Dual AI Key Rotation cho Literature Bot.
- **01/04/2026:** Hoàn thiện 100% project [[Antigravity Counter]] (Flutter Premium Alpha) phong cách Neumorphism.
- **08/04/2026:** Cài đặt Context 7 MCP để hỗ trợ code chính xác hơn.
- **13/04/2026:** Thiết lập kết nối Obsidian và đồng bộ kiến thức từ NotebookLM sang Vault.

---
*Ghi chú: Tài liệu này được tổng hợp tự động bởi [[Antigravity Assistant]].*