# TechBank ATM – AI Prompt Log

## Mục đích sử dụng AI

AI được sử dụng với vai trò đối tác brainstorm, logic reviewer và tester theo đúng phạm vi đề bài. AI hỗ trợ rà soát điều kiện, tìm điểm mù và chuẩn bị câu hỏi vấn đáp. AI không được yêu cầu viết mã nguồn lập trình.

## Prompt 1 – Rà soát biến và điều kiện

**Prompt:**

> Dựa trên yêu cầu nghiệp vụ ATM, hãy giúp tôi rà soát danh sách biến trạng thái cần có và các điều kiện rẽ nhánh. Không viết code. Giải thích ngắn gọn vai trò của từng biến và điều kiện.

**Mục đích:** Kiểm tra xem các biến như `wrongPIN`, `inputMoney`, `availableMoney`, `systemAvailability`, `cancel` và `printBill` đã đủ để mô tả nghiệp vụ chưa.

## Prompt 2 – Kiểm tra vòng lặp PIN

**Prompt:**

> Với biến `wrongPIN` khởi tạo bằng 0, hãy kiểm tra logic giới hạn tối đa 3 lần nhập sai PIN. Thời điểm nào cần tăng biến và kiểm tra điều kiện để lần sai thứ ba dẫn đến nuốt thẻ ngay? Không viết code.

**Mục đích:** Tránh lỗi cho phép khách hàng nhập sai quá 3 lần hoặc chỉ phát hiện lần sai thứ ba ở lượt nhập tiếp theo.

## Prompt 3 – Kiểm tra vòng lặp nhập tiền và Cancel

**Prompt:**

> Nếu khách nhập số tiền không phải bội số 50.000 VNĐ liên tục, Flowchart cần có điều kiện nào để tránh người dùng bị mắc trong vòng lặp? Nên đặt kiểm tra nút Cancel ở vị trí nào để khách luôn hủy được?

**Mục đích:** Xác nhận vòng lặp nhập tiền có lối thoát và không phụ thuộc vào việc khách nhập đúng số tiền.

## Prompt 4 – Rà soát điều kiện số dư

**Prompt:**

> Hãy kiểm tra điều kiện số dư cho nghiệp vụ phải giữ lại tối thiểu 50.000 VNĐ. So sánh cách diễn đạt `inputMoney <= availableMoney - 50000` với việc chỉ kiểm tra `availableMoney > 50000`. Cho ví dụ số liệu để chỉ ra sự khác nhau. Không viết code.

**Mục đích:** Phát hiện điều kiện chỉ kiểm tra số dư còn lại mà không kiểm tra số tiền khách thực sự muốn rút.

## Prompt 5 – Sinh kịch bản kiểm thử tĩnh

**Prompt:**

> Hãy đề xuất các test case để kiểm thử Flowchart ATM gồm: PIN đúng ngay lần đầu; PIN sai hai lần rồi đúng lần thứ ba; nhập số tiền sai bội số rồi nhập lại đúng; hủy khi đang nhập tiền; PIN sai đủ ba lần; số dư không đủ; ATM không đủ tiền; chọn và không chọn in biên lai. Trình bày dữ liệu đầu vào và kết quả mong đợi, không viết code.

**Mục đích:** Tạo dữ liệu kiểm thử để dò tay theo các mũi tên của Flowchart.

## Prompt 6 – Rà soát Flowchart từ tài liệu của tôi

**Prompt thực tế của phiên làm việc này:**

> Dựa vào file của tôi và yêu cầu đề bài tạo cho tôi các file md để tôi nộp, bao gồm cả câu hỏi vấn đáp.

**Mục đích:** Đối chiếu sơ đồ và các trace table trong tài liệu đã nộp thử, phát hiện các điểm chưa khớp với yêu cầu nghiệp vụ, chuẩn hóa bảng kiểm thử và chuẩn bị câu hỏi vấn đáp.

## Kết quả và quyết định của học viên

- Giữ cách đặt tên biến gần với bản thiết kế ban đầu.
- Chỉnh logic đếm PIN để kiểm tra ngay sau mỗi lần nhập sai.
- Đặt Cancel ở bước nhập tiền trước các điều kiện kiểm tra số tiền.
- Dùng điều kiện số dư khả dụng `inputMoney <= availableMoney - 50000`.
- Chỉ cập nhật số dư và tiền mặt ATM sau khi tất cả điều kiện hợp lệ.
- Bổ sung Case 3 để thể hiện hủy giao dịch ngay lập tức.
- Bổ sung các test case biên và câu hỏi vấn đáp để chuẩn bị bảo vệ.

## Lưu ý về tính trung thực của nhật ký

Các prompt trên là nội dung prompt được sử dụng hoặc được chuẩn hóa để mô tả mục đích trao đổi trong quá trình hoàn thiện tài liệu. Nếu giảng viên yêu cầu bản ghi hội thoại nguyên văn, học viên cần đính kèm hoặc sao chép lịch sử chat thực tế; không nên trình bày phần tóm tắt này như một bản export nguyên văn.
