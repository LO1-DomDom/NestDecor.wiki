# NestDecor - AI-Powered Room Decoration App
> **Môn học:** CO3043 – Mobile Application Development  
> **Giảng viên hướng dẫn:** Hoàng Lê Hải Thanh
> **Nhóm thực hiện:** L01- DomDom

---

## Tổng quan Dự án
**NestDecor** là ứng dụng di động hỗ trợ người dùng lập kế hoạch trang trí phòng dựa trên ảnh không gian thực tế, phong cách mong muốn và ngân sách. Ứng dụng sử dụng **Gemini API** để nhận diện vật dụng, phân tích nhu cầu và đánh giá sản phẩm, **SerpAPI (Google Shopping)** để tìm sản phẩm, cùng **backend Node.js + Express** để kiểm tra ngân sách và xây dựng phương án theo từng nhu cầu ưu tiên.

Kết quả là **danh sách sản phẩm có thông tin nguồn và giá tham khảo**, tổng ngân sách, giải thích lựa chọn và **gợi ý khu vực bố trí trên ảnh phòng bằng marker/callout**. Đây là hướng dẫn trực quan, **không phải mô phỏng 3D, AR hay xác nhận kích thước/vị trí lắp đặt chính xác**. Người dùng có thể thay đổi hoặc loại bỏ sản phẩm, theo dõi tổng tiền và lưu phương án trên thiết bị. Phương án ban đầu có thể thiếu món so với yêu cầu và sẽ kèm cảnh báo; khi chỉnh sửa, ứng dụng cho phép thử lựa chọn vượt ngân sách nhưng chỉ cho lưu nếu tổng tiền không vượt giới hạn và còn ít nhất một món. AI và tìm kiếm cần Internet; ảnh và yêu cầu được gửi lên dịch vụ đám mây sau khi người dùng đồng ý.

## Thành viên nhóm & Phân công
| STT | Họ và Tên | MSSV | Vai trò chính | Hạng mục phụ trách Assignment 1 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Nguyễn Nam Phương | 2212698 | Lead Product Research | Research, Evidence Plan & Evidence Evaluation |
| 2 | Phan Huy Thịnh | 2313305 | Market Analyst | Existing Solutions & Business Canvas |
| 3 | Nguyễn Văn Đức | 2310790 | Product Owner | MVP Scope, User Stories & Critical User Flows |
| 4 | **Nguyễn Hoàng Gia Bảo** | 2310242 | Technical Lead & Coordinator | Project Foundation, Wiki Setup, Direction & Rationale |

## Liên kết Nhanh
* **GitHub Organization:** [LO1-DomDom](https://github.com/LO1-DomDom)
* **GitHub Project Board:** [Projects](https://github.com/orgs/LO1-DomDom/projects/1)
* **Source Code:** [NestDecor](https://github.com/LO1-DomDom/NestDecor)
* **Android Release:** [v1.0.1 – GitHub Releases](https://github.com/LO1-DomDom/NestDecor/releases/tag/v1.0.1)
* **API & State Contract:** [API_STATE_CONTRACT.md](https://github.com/LO1-DomDom/NestDecor/blob/main/docs/API_STATE_CONTRACT.md)
* **Monitoring & User Testing:** [MONITORING.md](https://github.com/LO1-DomDom/NestDecor/blob/main/docs/MONITORING.md)
* **AI Assistance:** [AI_ASSISTANCE.md](https://github.com/LO1-DomDom/NestDecor/blob/main/AI_ASSISTANCE.md)