# Nhà Đất Đắc Địa · Skill + MCP cho AI agent (bản thử)

Bài tập Build to Own Master tuần 8 của Trương Tiên Phong, sản phẩm [nhadatdacdia.vn](https://nhadatdacdia.vn).

## 1. Skill: `viet-tin-dac-dia`

[`skills/viet-tin-dac-dia/SKILL.md`](skills/viet-tin-dac-dia/SKILL.md) — biến thông tin thô của môi giới (tin Zalo, ghi âm, ghi chú) thành tin đăng đúng sự thật, đúng giọng Đắc Địa, soát 9 điểm, rồi dừng chờ môi giới duyệt. Đây là việc môi giới làm lại mỗi ngày và tôi đã phải sửa tay nhiều lần (giá tiêu đề lệch giá thật, khen "sát hồ" mà không có hồ, lộ thông tin chủ đất).

Cài vào Claude Code: chép thư mục `skills/viet-tin-dac-dia` vào `~/.claude/skills/`, hoặc cài cả repo như một plugin.

## 2. MCP server

**URL:** `https://dacdia-mcp.truongtienphong.workers.dev/mcp` (Streamable HTTP, không cần đăng nhập, không cần key)

Trang kết nối: https://dacdia-mcp.truongtienphong.workers.dev/ · Bản nháp do AI tạo: https://dacdia-mcp.truongtienphong.workers.dev/ban-nhap

| Tool | Quyền | Việc |
|---|---|---|
| `xem_tin_mau` | Đọc | Xem tin đăng mẫu, lọc theo xã và giá |
| `soat_tin` | Đọc | Soát một bản tin theo luật Đắc Địa, không lưu gì |
| `xem_ban_nhap` | Đọc | Xem các bản nháp đã tạo |
| `tao_ban_nhap_tin` | Ghi (hẹp) | Tạo 1 bản nháp "Chờ môi giới duyệt" trong kho THỬ |

**Không bao giờ cho AI:** đăng tin thật, sửa/xoá tin, đổi giá, đụng tiền hay thông tin chủ đất. Vì server không đăng nhập (ai có URL cũng gọi được), tool ghi chỉ ghi vào kho thử (Cloudflare KV, tự xoá sau 30 ngày, tối đa 300 bản), không chạm dữ liệu thật.

Thêm vào Claude: Settings → Connectors → Add custom connector → dán URL. Claude Code: `claude mcp add --transport http dacdia https://dacdia-mcp.truongtienphong.workers.dev/mcp`.

Mã nguồn: [`mcp/src/index.js`](mcp/src/index.js) (Cloudflare Worker). Deploy: `cd mcp && npm i && npx wrangler deploy`.

## Rule giữ lại

- Skill: chỉ viết skill cho quy trình đã làm tay; mọi con số thiếu ghi [CẦN XÁC NHẬN], không đoán.
- MCP: server không đăng nhập thì tool ghi chỉ chạm kho thử, và mô tả mỗi tool phải nói rõ "CHỈ ĐỌC" hay "CÓ GHI".
