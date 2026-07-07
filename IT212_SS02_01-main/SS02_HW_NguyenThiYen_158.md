```# BÀI 1: Phân tích & Lựa chọn công cụ tối ưu dựa trên Context Window và Context Switching

## Đáp án lựa chọn: Phương án C

## 1. Phân tích vì sao phương án C là tối ưu nhất

Phương án C là lựa chọn tốt nhất vì sử dụng đúng công cụ cho đúng loại tác vụ, giúp tận dụng khả năng quản lý ngữ cảnh (Context Window) của từng loại AI và giảm thiểu việc chuyển đổi ngữ cảnh (Context Switching) trong quá trình lập trình.

### Viết tài liệu hướng dẫn API (API Guide)

Sử dụng Web Chat là phù hợp vì đây là tác vụ thiên về xử lý ngôn ngữ tự nhiên, mô tả nghiệp vụ và trình bày tài liệu dưới dạng Markdown. Các mô hình AI trên Web Chat có khả năng tạo nội dung, tổ chức ý tưởng và diễn đạt tốt, giúp tạo ra tài liệu API rõ ràng và dễ hiểu.

### Tái cấu trúc lớp Book trên nhiều tệp tin

Sử dụng Trợ lý lập trình cấp cao (Agentic/Repository-wide Assistant) là lựa chọn tối ưu vì tác vụ này yêu cầu AI hiểu được mối quan hệ giữa nhiều tệp như `Book.java`, `BookService.java`, `BookController.java` và `BookRepository.java`. Công cụ này có khả năng phân tích toàn bộ repository, nắm được ngữ cảnh của dự án và thực hiện các thay đổi đồng bộ giữa các tệp, hạn chế việc bỏ sót hoặc tạo ra sự không nhất quán trong mã nguồn.

### Sửa lỗi cú pháp nhỏ (Quick Fix)

Sử dụng Inline Code Assistant là phù hợp nhất vì công cụ này hoạt động trực tiếp trong IDE, có thể truy cập ngữ cảnh cục bộ tại vị trí con trỏ đang chỉnh sửa. Lập trình viên không cần sao chép mã sang công cụ khác, giúp sửa lỗi nhanh, duy trì luồng làm việc và giảm sự gián đoạn.

### Lợi ích của phương án C

* Tận dụng đúng khả năng của từng loại công cụ AI.
* Quản lý ngữ cảnh hiệu quả: tác vụ nhỏ sử dụng ngữ cảnh cục bộ, tác vụ lớn sử dụng ngữ cảnh toàn bộ dự án.
* Giảm thiểu việc chuyển đổi giữa IDE và các công cụ bên ngoài, giúp duy trì mạch suy nghĩ của lập trình viên.
* Tăng tốc độ phát triển phần mềm và giảm nguy cơ xảy ra lỗi do thao tác thủ công.

---

## 2. Nhược điểm của phương án A

Phương án A sử dụng Web Chat cho cả ba tác vụ nên chưa tối ưu.

* Khi refactor nhiều tệp tin, lập trình viên phải liên tục sao chép mã nguồn từ IDE sang Web Chat và sao chép kết quả ngược trở lại, gây ra nhiều lần chuyển đổi ngữ cảnh (Context Switching).
* Web Chat bị giới hạn bởi Context Window, nên khi số lượng tệp hoặc lượng mã nguồn quá lớn, AI có thể không tiếp nhận đầy đủ ngữ cảnh của toàn bộ dự án, dẫn đến các thay đổi không đồng nhất.
* Quá trình sao chép thủ công giữa các công cụ làm tăng nguy cơ sai sót.
* Đối với các lỗi cú pháp nhỏ, việc sử dụng Web Chat làm mất thời gian hơn so với sửa trực tiếp bằng công cụ hỗ trợ trong IDE.

---

## 3. Nhược điểm của phương án B

Phương án B sử dụng Inline Code Assistant cho toàn bộ tác vụ cũng không phải lựa chọn tối ưu.

* Inline Code Assistant phù hợp với các chỉnh sửa nhỏ hoặc gợi ý mã tại vị trí hiện tại, nhưng thường chỉ có phạm vi ngữ cảnh hẹp trong tệp đang mở.
* Khi cần refactor đối tượng `Book` trên nhiều tệp phụ thuộc lẫn nhau, công cụ này có thể không hiểu đầy đủ cấu trúc của toàn bộ dự án và dễ bỏ sót các thay đổi liên quan.
* Việc viết một tài liệu API hoàn chỉnh đòi hỏi khả năng xử lý văn bản dài, tổ chức nội dung và trình bày tốt hơn, điều mà Web Chat đáp ứng hiệu quả hơn.
* Nếu cố sử dụng Inline Assistant cho các tác vụ lớn, lập trình viên phải tự chuyển đổi qua nhiều tệp và cung cấp thêm thông tin, làm giảm năng suất làm việc.

---

## 4. Kết luận

Phương án C là lựa chọn tối ưu nhất vì kết hợp ưu điểm của từng loại công cụ AI:

* **Web Chat:** Hỗ trợ viết tài liệu API và các tác vụ xử lý ngôn ngữ tự nhiên.
* **Agentic/Repository-wide Assistant:** Hỗ trợ phân tích toàn bộ dự án và thực hiện refactor đồng bộ trên nhiều tệp.
* **Inline Code Assistant:** Hỗ trợ sửa lỗi nhỏ nhanh chóng ngay trong IDE.

Cách phân bổ này giúp khai thác hiệu quả Context Window của từng công cụ, giảm thiểu Context Switching, nâng cao năng suất lập trình và đảm bảo tính nhất quán của mã nguồn.```
