# BÀI 1: Phân tích & Lựa chọn công cụ tối ưu (Context Management)

## 1. Đáp án lựa chọn

**C**

---

## 2. Phân tích phương án C (tối ưu)

Phương án C phân chia công cụ theo đúng bản chất của từng loại nhiệm vụ, giúp tối ưu hiệu suất làm việc và giảm **context switching**:

### 2.1. Viết tài liệu API Guide → Web Chat

* Phù hợp với tác vụ sinh nội dung ngôn ngữ.
* Web Chat mạnh trong:

    * Viết tài liệu Markdown
    * Diễn giải nghiệp vụ
    * Tổ chức cấu trúc API rõ ràng

➡ Không cần truy cập codebase → không tiêu tốn context dự án.

---

### 2.2. Refactor Book đa file → Agentic / Repository-wide Assistant

* Đây là tác vụ có **phạm vi ngữ cảnh toàn dự án**:

    * Book.java
    * BookService.java
    * BookController.java
    * BookRepository.java

* Yêu cầu:

    * Hiểu dependency giữa các lớp
    * Đồng bộ logic xuyên tầng
    * Tránh breaking changes

➡ Agentic assistant phù hợp vì:

* Có khả năng đọc toàn repo
* Giữ context dài (large context window)
* Thực hiện thay đổi đồng bộ nhiều file

---

### 2.3. Quick Fix cú pháp → Inline Code Assistant

* Lỗi nhỏ như thiếu `;` hoặc sai kiểu dữ liệu.
* Đặc điểm:

    * Local scope
    * Thời gian xử lý ngắn
    * Không cần hiểu toàn dự án

➡ Inline assistant tối ưu vì:

* Sửa trực tiếp tại dòng code
* Không cần chuyển đổi ngữ cảnh
* Giảm latency tối đa

---

## 3. Phân tích các phương án sai

### ❌ Phương án A: Web Chat cho toàn bộ tác vụ

* Phải copy/paste liên tục giữa IDE và trình duyệt
* Gây:

    * Context switching cao
    * Dễ sai khi xử lý nhiều file
    * Không phù hợp refactor đa file

➡ Đặc biệt kém hiệu quả với hệ thống nhiều module.

---

### ❌ Phương án B: Inline assistant cho toàn bộ tác vụ

* Chỉ mạnh ở:

    * autocomplete
    * sửa lỗi cục bộ

* Hạn chế:

    * Không phù hợp viết tài liệu dài (API Guide)
    * Không xử lý tốt refactor đa file (thiếu repository-wide context)

➡ Không tận dụng được khả năng reasoning mức hệ thống.

---

## 4. Kết luận

Phương án C là tối ưu vì:

* Phân tách đúng theo mức độ ngữ cảnh (local / global / language task)
* Giảm context switching
* Tối ưu năng suất phát triển trong IDE + AI workflow hiện đại
