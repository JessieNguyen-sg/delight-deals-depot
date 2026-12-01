# Tổng hợp Subagent của JC

Gom toàn bộ nội dung về Subagent đã làm và đã bàn trong phiên "Subagent creation" (26/10–04/11/2026).

## 1. Học từ buổi Zoom "Trợ lý ảo biết tuốt" (mẫu Uyên Linh)
- Sơ đồ Miro "CONTENT VIRAL": **Làm được việc → DNA của sếp → AI mới**; "nhân bản" cách làm của mình thành một nhân viên.
- Uyên Linh có 7 mảng: Đăng bài, Tạo ảnh, Tạo APP, Chăm sóc khách hàng, Chốt đơn bán hàng, Văn hoá, Tuyển dụng.
- **Danh tính** ghi trong `CLAUDE.md`; mọi câu trả lời mở bằng tên agent (🌸 Uyên Linh:).
- **Sổ tay học việc** đọc đầu mỗi phiên; sau mỗi việc ghi 3 thứ: cách sếp làm, chỗ sếp sửa, quy trình.
- **Tự cải tiến:** việc lặp 2–3 lần → đề xuất đóng gói thành Skill hoặc Subagent.
- **Lưu ý:** agent không tự học ngầm giữa các phiên, chỉ nhớ những gì đã ghi vào sổ. Việc khó hoàn tác (xoá, gửi tin, đăng bài, chi tiền) luôn hỏi trước.

## 1b. Học từ Cẩm nang Phong Menly (Công xưởng Subagent)
- Mỗi Agent chỉ một năng lực, kế thừa luật chung, báo cáo về Agent Tổng (Cole), không tự mở rộng quyền.
- Việc nào cũng bắt đầu từ đầu ra và chỉ "xong" khi qua quality gate.
- Quyền chia 2 nhóm: tự làm (nháp, file mới, sửa lỗi hoàn tác được) và phải dừng hỏi (đăng, gửi, chi tiền, mật khẩu/OTP, xoá, chia sẻ).
- Mã nhân viên A01–A99; sau mỗi lần tạo/sửa subagent thì sao lưu vào `CLAUDE_BACKUP` trên Drive.
- Chi tiết áp dụng cho Chị Tư: xem `so-tay-hoc-viec-chi-tu.md` mục 2–3.

## 2. Subagent đã tạo
| Tên | File | Việc |
|---|---|---|
| 🌷 A30 Chị Tư Viết Bài | `chi-tu-viet-bai.md` | Viết content tiếng Việt, kịch bản, caption, hashtag; tự thêm cụm cuối bài theo brand |
| Sổ tay của Chị Tư | `so-tay-hoc-viec-chi-tu.md` | Nguyên tắc vận hành + giọng văn, chỗ JC sửa, quy trình lặp lại |

## 3. Đội hiện có (Skill của JC) đối chiếu 7 mảng Uyên Linh
| Mảng | Người phụ trách |
|---|---|
| Đăng bài | Chị Tư + skill đăng bài Facebook |
| Tạo ảnh | skill ảnh The Jessie / poster sản phẩm |
| Chăm sóc khách | Chị Ba Vy |
| Nghiên cứu ý tưởng | Chị Hai My |
| SEO video | Út Chi |
| **Chốt đơn bán hàng** | **chưa có — đề xuất tạo tiếp** |
| Văn hoá / Tuyển dụng | chưa cần |

## 4. Việc tiếp theo
1. JC gửi 1–2 bài đã đăng ưng ý → rút giọng văn vào sổ tay Chị Tư.
2. Tạo subagent **Chốt đơn** (báo giá, chốt đơn, theo dõi khách) cho 3 Sisters, Viet Food, JCExpress.
3. Việc nào lặp 2–3 lần → đóng gói thành Skill.
