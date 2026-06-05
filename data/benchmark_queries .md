# Benchmark Queries & Gold Answers — Quy chế Nội bộ Công ty

---

## Document Set

| # | Tài liệu | Policy ID | Category | Language | Policy Type | Mục đích retrieval |
|---|----------|-----------|----------|----------|-------------|--------------------|
| 1 | `policy_leave_vn.md` | `HR-001` | `hr` | `vi` | `leave_absence` | Trả lời về phép năm, nghỉ ốm, nghỉ không lương, quy trình xin nghỉ |
| 2 | `policy_remote_work_vn.md` | `HR-002` | `hr` | `vi` | `remote_work` | Trả lời về WFH, điều kiện áp dụng, đăng ký, bảo mật khi làm từ xa |
| 3 | `policy_expenses_vn.md` | `FIN-001` | `finance` | `vi` | `travel_expense` | Trả lời về công tác phí, khách sạn, vé máy bay, hoàn ứng |
| 4 | `policy_it_security_vn.md` | `IT-001` | `it` | `vi` | `it_security` | Trả lời về mật khẩu, MFA, phishing, thiết bị, cloud, incident response |
| 5 | `policy_code_of_conduct_vn.md` | `COM-001` | `compliance` | `vi` | `conduct_ethics` | Trả lời về đạo đức, quà tặng, xung đột lợi ích, báo cáo vi phạm |

## Metadata Schema

| Trường metadata | Kiểu | Ví dụ | Vì sao hữu ích |
|-----------------|------|-------|----------------|
| `source` | string | `data/policy_leave_vn.md` | Truy vết chunk về file gốc |
| `policy_id` | string | `HR-001` | Lọc chính xác theo tài liệu/chính sách |
| `category` | string | `hr`, `finance`, `it`, `compliance` | Giảm nhiễu giữa các phòng ban |
| `lang` | string | `vi` | Hữu ích nếu nhóm mở rộng sang tài liệu song ngữ |
| `policy_type` | string | `remote_work` | Lọc chi tiết hơn category khi cùng phòng ban có nhiều policy |
| `chunk_index` | int | `7` | Truy vết vị trí chunk trong tài liệu sau khi chunking |

---

## Benchmark Queries

| # | Query | Gold Answer | Expected Source / Evidence Section | Recommended Metadata Filter |
|---|-------|-------------|------------------------------------|-----------------------------|
| 1 | Quy định về việc đóng bảo hiểm của công ty đối với nhân viên trong thời gian nghỉ phép năm và nghỉ không hưởng lương dài ngày khác nhau thế nào? | Nhân viên nghỉ phép năm hợp lệ vẫn được xem là hưởng lương bình thường và công ty tiếp tục đóng đầy đủ các khoản bảo hiểm bắt buộc như BHXH, BHYT. Ngược lại, nếu nhân viên nghỉ không hưởng lương vượt quá 14 ngày làm việc trong một tháng, tháng đó công ty không đóng BHXH, BHYT theo quy định. | `policy_leave_vn.md`; sections `2.1. Số ngày phép tiêu chuẩn` và `4.3. Nghỉ Không hưởng lương` | `{"policy_id": "HR-001"}` |
| 2 | Hạn mức thanh toán chi phí khách sạn tối đa cho nhân viên và quản lý cấp trung khi đi công tác tại Hà Nội, TP.HCM, Đà Nẵng và các tỉnh khác được quy định cụ thể là bao nhiêu? | Tại Hà Nội, TP.HCM, Đà Nẵng: nhân viên/chuyên viên/trưởng nhóm tối đa 1,500,000 VND mỗi đêm; quản lý cấp trung tối đa 3,000,000 VND mỗi đêm. Tại các tỉnh/thành phố khác: nhân viên/chuyên viên/trưởng nhóm tối đa 1,000,000 VND mỗi đêm; quản lý cấp trung tối đa 2,000,000 VND mỗi đêm. | `policy_expenses_vn.md`; section `5.2. Hạn mức lưu trú tối đa` | `{"category": "finance"}` |
| 3 | Hạng ghế thương gia (Business Class) khi đi máy bay chỉ được áp dụng trong những trường hợp đặc biệt nào đối với nhân viên tháp tùng hoặc quản lý? | Business Class chỉ được áp dụng cho chuyến bay quốc tế dài hơn 8 tiếng bay liên tục, dành cho C-level hoặc nhân viên tháp tùng Chủ tịch/Tổng Giám đốc nếu được duyệt đặc cách. Trường hợp nhân viên có vấn đề sức khỏe đặc biệt phải có giấy chứng nhận bác sĩ chuyên khoa và phê duyệt bằng văn bản từ Tổng Giám đốc cùng Giám đốc Nhân sự. | `policy_expenses_vn.md`; section `4.1. Vé máy bay` | `{"policy_id": "FIN-001"}` |
| 4 | Những đối tượng hoặc vai trò nhân viên nào không được áp dụng chính sách làm việc từ xa (WFH), và quy định về việc đăng ký các ngày WFH trong tuần là gì? | Không áp dụng WFH cho lễ tân, trực tổng đài, vận hành kho bãi, quản lý tài sản văn phòng, tài xế, sales field, kỹ thuật viên bảo trì phần cứng/hạ tầng mạng, nhân viên thử việc hoặc nhân viên trong 2 tháng onboarding đầu tiên. Nhân viên đủ điều kiện được đăng ký tối đa 2 ngày WFH mỗi tuần, không cộng dồn, không đăng ký liên tiếp Thứ Sáu và Thứ Hai tuần kế tiếp, và ngày WFH phải xen kẽ ngày lên văn phòng. | `policy_remote_work_vn.md`; sections `2.2. Đối tượng KHÔNG được áp dụng` và `3.1. Hạn mức số ngày đăng ký` | `{"policy_id": "HR-002"}` |
| 5 | Khi WFH, nhân viên phải đáp ứng yêu cầu nào về Internet tốc độ cao, điện dự phòng, môi trường họp video, VPN và Wi-Fi công cộng? | Khi WFH, nhân viên phải có Internet tốc độ cao, kết nối ổn định, điện dự phòng; nếu mất điện/mạng quá 2 tiếng thì phải chuyển đến quán cà phê an toàn hoặc lên công ty. Môi trường làm việc phải yên tĩnh, họp video bật camera, trang phục lịch sự và blur background. Về bảo mật, nhân viên phải dùng VPN công ty để kết nối hệ thống nội bộ, không dùng Wi-Fi công cộng không có mật khẩu, và vẫn phải tuân thủ các quy định trong IT Security Policy. | `policy_remote_work_vn.md`; sections `6.1. Yêu cầu hạ tầng cá nhân` và `6.2. Tiêu chuẩn Bảo mật CNTT WFH` | `{"policy_id": "HR-002", "policy_type": "remote_work"}` |

---

## Ghi chú đánh giá

- Query #2 và #3 nên retrieve được chunk từ `finance`.
- Query #4 và #5 dễ bị lẫn giữa `policy_remote_work_vn.md` và `policy_it_security_vn.md`; vì vậy metadata filter theo `policy_id` hoặc `policy_type` sẽ giúp kiểm tra metadata utility.
- Một query được tính tốt nếu top-3 có ít nhất một chunk chứa đúng evidence section, và agent answer bám sát gold answer.
