Đáp án lựa chọn
Phương án B

Lý do lựa chọn phương án B

Phương án B là prompt tối ưu nhất vì chứa đầy đủ 5 thành phần quan trọng của một prompt hiệu quả:

1. Vai trò (Role)
   Chỉ định AI đóng vai Java Senior Developer.
   Giúp AI áp dụng tư duy Clean Code và kinh nghiệm refactor.
2. Mục tiêu (Goal)
   Nêu rõ yêu cầu: chuyển logic if-else lồng nhau sang guard clauses (return sớm).
   Phù hợp chính xác với đề bài.
3. Ngữ cảnh (Context)
   Xác định rõ đối tượng là class DiscountService có logic rẽ nhánh phức tạp.
   Giúp AI hiểu đúng vấn đề cần giải quyết.
4. Ràng buộc (Constraints)
   Giữ nguyên nghiệp vụ tính chiết khấu.
   Không thay đổi kiểu dữ liệu đầu vào/đầu ra.
   Sử dụng Java 11.

Các ràng buộc này giúp tránh việc AI làm thay đổi logic của chương trình.

5. Định dạng đầu ra (Output Format)
   Yêu cầu trả về mã nguồn Java hoàn chỉnh.
   Có giải thích ngắn bằng tiếng Việt.
   Kết quả rõ ràng, dễ kiểm tra và sử dụng.
   Lý do loại trừ các phương án khác
   Phương án A

"Tái cấu trúc code Java trên để nó đẹp hơn."

Nhược điểm:

Mục tiêu quá mơ hồ, không nêu rõ phải dùng guard clauses.
Không có ràng buộc bảo toàn nghiệp vụ.
Không quy định định dạng đầu ra.

=> AI có thể refactor theo nhiều cách khác nhau và không đúng yêu cầu.

Phương án C

"Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

Nhược điểm:

Stream API không phù hợp với bài toán xử lý điều kiện đơn giản.
Tập trung vào viết ngắn gọn thay vì dễ đọc và dễ bảo trì.
Không yêu cầu guard clauses.
Có nguy cơ làm thay đổi logic nghiệp vụ.

=> Đi lệch mục tiêu của đề bài.
