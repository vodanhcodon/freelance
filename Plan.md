# Kế hoạch sắp xếp công việc cho 3 dự án

## 1. Bối cảnh hiện tại

Bạn đang tham gia **3 dự án cùng lúc** với cấu hình như sau:

- **SKB:** làm **Tech Lead**, team có **2 member** gồm **bạn và 1 dev**
- **STOA:** làm **Tech Lead**, team có **2 member** gồm **bạn và 1 dev**
- **OKI:** làm **Tech Lead + Developer**

Mục tiêu của kế hoạch này là:

- Sắp xếp công việc hợp lý giữa 3 dự án
- Định nghĩa rõ role và trách nhiệm ở từng dự án
- Giảm quá tải do phải chuyển context liên tục
- Đảm bảo delivery ổn định mà vẫn giữ chất lượng kỹ thuật

---

## 2. Nguyên tắc phân bổ thời gian tổng thể

Không nên chia đều thời gian theo kiểu **33% - 33% - 33%**. Cách hiệu quả hơn là chia theo **vai trò** và **mức độ can thiệp thực tế**.

### Đề xuất phân bổ thời gian

| Dự án | Vai trò của bạn | Tỷ trọng thời gian | Mục tiêu chính |
|---|---|---:|---|
| SKB | Tech Lead | 20–25% | Giữ nhịp delivery, kiểm soát chất lượng, xử lý risk cho thành viên |
| STOA | Tech Lead | 20–25% | Định hướng kỹ thuật, chia việc, review, unblock cho thành viên |
| OKI | Tech Lead + Dev | 50–60% | Thiết kế kỹ thuật + trực tiếp code/document của dụ án |

### Lý do

- Ở **SKB/STOA**, giá trị lớn nhất nằm ở việc **lead team nhỏ**, không phải ôm code chi tiết liên tục.
- Vì mỗi dự án chỉ có **2 membermember**, cần phân vai cực rõ để tránh việc mọi thứ đều dồn về techlead.
- Ở **OKI**, vừa phải ra quyết định kỹ thuật vừa trực tiếp tạo output, nên cần nhiều thời gian deep work hơn.

---

## 3. Định nghĩa role của bạn theo từng loại dự án

## 3.1. Role khi làm Tech Lead (SKB/STOA)

### Chịu trách nhiệm

- Chốt hướng kiến trúc
- Định nghĩa coding standard / convention
- Break down backlog thành task rõ ràng
- Phân công task hợp lý cho dev còn lại trong team
- Review PR và đảm bảo chất lượng kỹ thuật
- Gỡ blocker kỹ thuật cho team
- Theo dõi tiến độ kỹ thuật sát timeline
- Cảnh báo sớm risk: chậm tiến độ, scope tăng, nợ kỹ thuật, dependency

### Không nên ôm

- Code các task nhỏ lẻ phát sinh liên tục
- Fix bug vặt thay cho dev
- Viết quá chi tiết mọi thứ nếu dev tự làm được
- Test thay toàn bộ team
- Nhảy vào xử lý mọi việc thay vì để dev ownership

### Mindset đúng

**Tech Lead không phải người code nhiều nhất.**
Tech Lead là người giúp team đi đúng hướng, ra quyết định đúng lúc, và giảm sai sót ở cấp hệ thống.

Với team chỉ có **2 người**, càng cần tránh trở thành điểm nghẽn duy nhất cho mọi quyết định và mọi task kỹ thuật.

---

## 3.2. Role khi làm Tech Lead + Dev (OKI)

Ở dự án này, đang đóng 2 vai trò cùng lúc, vì vậy cần tách rõ:

### Tech Lead

- Chốt thiết kế tổng thể
- Phân chia module / luồng / API contract
- Chọn thứ tự implementation để giảm risk
- Đặt quality bar
- Ra quyết định về refactor, technical debt, scope kỹ thuật

### Developer

- Trực tiếp implement core module
- Handle các phần khó hoặc critical path
- Tạo structure để phần còn lại dễ follow
- Viết test cho các luồng quan trọng
- Hỗ trợ release, monitor, fix issue quan trọng

---

## 4. Đề xuất structure role cho từng dự án

## 4.1. SKB/STOA – là Tech Lead

### Cấu trúc role

- **Tech Lead**
  - Chịu trách nhiệm technical direction
  - Chia sprint / task
  - Review code
  - Unblock dev
  - Kiểm soát chất lượng kỹ thuật

- **Feature Owner**
  - Ownership các feature business chính
  - Chủ động estimate, update tiến độ
  - Self-test trước khi tạo PR
  - Chủ động báo blocker trong ngày

### Cách vận hành

- Mỗi tuần chỉ nên có **1 objective chính**
- Chia task đủ nhỏ để dev hoàn thành trong **1–2 ngày**
- PR không để tồn quá lâu
- Blocker kỹ thuật phải escalate trong ngày
- Vì team chỉ có 2 người, cần thống nhất rõ việc nào bạn chỉ review và việc nào bạn sẽ trực tiếp nhảy vào hỗ trợ

---

## 4.2. OKI – là Tech Lead + Dev

### Vai trò của bạn nên chia thành 3 nhóm việc

#### 1. Planning / Lead

- Lên roadmap kỹ thuật tuần
- Chốt architecture và thứ tự làm
- Define done criteria
- Dự báo risk

#### 2. Coding

- Code phần core
- Review logic business quan trọng
- Merge và đảm bảo hệ thống chạy được

#### 3. Stabilization

- Test flow chính
- Fix staging / production issue nếu có
- Cleanup technical debt ở mức tối thiểu cần thiết

### Nguyên tắc làm việc

- Chỉ giữ **1–2 task coding chính mỗi ngày**
- Hạn chế task lẻ chen ngang liên tục
- Luôn có khung deep work không bị họp / chat làm vỡ nhịp
- Task nhỏ nên gom lại xử lý vào cuối ngày

---

## 5. Khung quản lý công việc cho cả 3 dự án

Bạn nên vận hành theo 3 lớp planning:

### 5.1. Portfolio level – toàn bộ 3 dự án

Câu hỏi cần trả lời mỗi tuần:

- Tuần này mỗi dự án cần đạt điều gì?
- Dự án nào đang rủi ro nhất?
- Bạn cần xuất hiện ở đâu để tạo ảnh hưởng lớn nhất?

### 5.2. Project level – theo từng dự án

Cần theo dõi:

- Sprint goal / weekly goal
- Task breakdown
- Owner từng task
- Deadline, blocker, dependency

### 5.3. Personal execution – quản lý chính bạn

Cần phân rõ:

- Block nào để lead
- Block nào để review
- Block nào để code
- Block nào để xử lý issue / follow-up

---

## 6. Template quản lý công việc

## 6.1. Project Weekly Board

Bạn có thể dùng trong Jira / Notion / Trello với các cột:

- Goal tuần
- Must-have tasks
- Nice-to-have tasks
- Blockers
- Risks
- Owner
- Review deadline

---

## 6.2. Daily update format cho dev

- **Hôm qua:** đã làm gì
- **Hôm nay:** sẽ làm gì
- **Blocker:** đang kẹt gì
- **Need review:** có PR nào cần xem không

---

## 6.3. Weekly self-review cho bạn

Cuối tuần tự check 5 câu:

1. Tuần này mình đã dành đủ thời gian cho Project C chưa?
2. Project A/B có bị lệch hướng vì thiếu review không?
3. Có task nào mình đang ôm thay dev không?
4. Có risk nào mình phát hiện quá muộn không?
5. Tuần sau nên bỏ bớt cái gì để tập trung hơn?

---

## 7. Cách ưu tiên khi cả 3 dự án đều gấp

Khi mọi thứ cùng urgent, không nên ưu tiên theo người nhắn nhiều nhất. Hãy ưu tiên theo thứ tự:

### Ưu tiên 1: Việc chặn người khác

Nếu bạn không xử lý thì cả team đứng.

### Ưu tiên 2: Việc nằm trên critical path

Chậm là milestone trễ.

### Ưu tiên 3: Việc có risk kỹ thuật cao

Càng phát hiện muộn, chi phí sửa càng lớn.

### Ưu tiên 4: Việc bạn là người duy nhất làm được

Ưu tiên hơn task mà dev khác có thể xử lý.

---

## 8. Kết luận

Mấu chốt để vận hành tốt 3 dự án cùng lúc là:

1. **Role rõ** – ở SKB/STOA vai trò lead nhiều hơn code, ở OKI cần code có chọn lọc
2. **Nhịp làm việc rõ** – planning, sync, checkpoint, wrap-up
3. **Task rõ** – nhỏ, có owner, có definition of done
4. **Lịch cá nhân rõ** – deep work, review, unblock, follow-up