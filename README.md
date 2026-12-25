# TechBank ATM – Flowchart hoàn thiện từ bản gốc

Sơ đồ này được dựng lại dựa trên Flowchart trang 1 trong file `[Exercise] Ngân hàng.pdf`, giữ lại tên biến và các bước nghiệp vụ chính của bản gốc.

## Những điểm đã chỉnh
1. Khi `inputPIN != systemPIN`, tăng `wrongPIN` rồi kiểm tra `wrongPIN >= 3` ngay lập tức. YES → Hold Card → End; NO → quay lại Input PIN.
2. Sau khi PIN đúng, chuyển thẳng đến Input Money; không kiểm tra `wrongPIN == 3` ở nhánh PIN đúng.
3. Đặt `cancel == true?` ngay sau Input Money. YES → Return Card → End. NO → tiếp tục kiểm tra số tiền.
4. Kiểm tra bội số 50.000 VNĐ. Nếu sai, Display Error và quay lại Input Money.
5. Kiểm tra số dư bằng `inputMoney <= availableMoney - 50000`. Nếu không đủ, Display Error và quay lại Input Money.
6. Kiểm tra ATM có đủ tiền chi trả bằng `inputMoney <= systemAvailability`. Nếu không đủ, Display “No service” → Return Card → End.
7. Chỉ sau khi tất cả điều kiện hợp lệ mới cập nhật `availableMoney` và `systemAvailability`, sau đó Cash out.
8. Giữ nhánh `printBill`: YES → Print Bill; NO → bỏ qua; cả hai đều Return Card → End.

## Files
- `atm_flowchart.png`: sơ đồ ảnh độ phân giải cao.
- `atm_flowchart.pdf`: bản PDF để nộp.
- `atm_flowchart.svg`: bản vector.
- `atm_flowchart.dot`: nguồn Graphviz có thể chỉnh sửa.
