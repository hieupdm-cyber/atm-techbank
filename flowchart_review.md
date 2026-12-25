# TechBank ATM – Flowchart Logic Review

## 1. Phạm vi

Tài liệu này rà soát sơ đồ Flowchart trong file `[Exercise] Ngân hàng.pdf` (trang 1) và ghi lại các điểm cần chỉnh sửa. Đây **không phải bản vẽ Flowchart thay thế**. Học viên cần tự cập nhật sơ đồ trên Draw.io/Lucidchart theo logic đã rà soát.

## 2. Biến trạng thái đề xuất

| Biến | Ý nghĩa | Giá trị/ghi chú |
|---|---|---|
| `systemPIN` | PIN đã đăng ký của khách hàng | Dữ liệu hệ thống |
| `inputPIN` | PIN khách hàng vừa nhập | Nhập mới mỗi lượt |
| `wrongPIN` | Số lần nhập PIN sai | Khởi tạo `0`; tăng 1 sau mỗi lần sai |
| `inputMoney` | Số tiền khách hàng muốn rút | Nhập mới mỗi lượt |
| `availableMoney` | Số dư tài khoản hiện tại | Ví dụ: 10.000.000 VNĐ |
| `minimumBalance` | Số dư tối thiểu phải giữ lại | `50.000` VNĐ |
| `systemAvailability` | Tiền mặt hiện có trong ATM | Ví dụ: 50.000.000 VNĐ |
| `cancel` | Khách hàng có yêu cầu hủy hay không | `true` / `false`; cần kiểm tra ngay tại bước nhập tiền |
| `printBill` | Khách hàng có muốn in biên lai không | `true` / `false` |

## 3. Các điều kiện rẽ nhánh

1. `inputPIN == systemPIN?`
   - YES: chuyển sang bước nhập số tiền.
   - NO: tăng `wrongPIN` lên 1, sau đó kiểm tra số lần sai.

2. `wrongPIN >= 3?`
   - YES: thông báo PIN sai quá số lần cho phép, nuốt thẻ, END.
   - NO: quay lại bước nhập PIN.

3. `cancel == true?`
   - YES: nhả thẻ, END.
   - NO: tiếp tục kiểm tra số tiền.
   - Điều kiện này phải được kiểm tra ở bước nhập tiền, trước khi xử lý các điều kiện hợp lệ của số tiền. Không được buộc khách hàng nhập đúng số tiền mới được hủy.

4. `inputMoney % 50000 == 0?`
   - YES: tiếp tục kiểm tra số dư.
   - NO: hiển thị lỗi và quay lại bước nhập tiền.

5. `inputMoney <= availableMoney - minimumBalance?`
   - YES: tiếp tục kiểm tra tiền mặt ATM.
   - NO: thông báo không đủ số dư khả dụng và quay lại bước nhập tiền.

6. `systemAvailability >= inputMoney?`
   - YES: tiếp tục giao dịch.
   - NO: thông báo “Hệ thống gián đoạn”, nhả thẻ, END.
   - Điều kiện này diễn đạt việc ATM có đủ tiền mặt để chi trả số tiền khách yêu cầu. Nếu đề bài được hiểu là chỉ kiểm tra ATM còn tiền hay đã hết tiền, cần xác nhận cách hiểu với giảng viên.

7. `printBill == true?`
   - YES: in biên lai.
   - NO: bỏ qua in biên lai.
   - Cả hai nhánh đều phải đi đến nhả thẻ và END.

## 4. Trình tự luồng nghiệp vụ cần thể hiện

1. START → khách hàng đưa thẻ vào.
2. Khởi tạo `wrongPIN = 0`.
3. Nhập PIN và kiểm tra PIN.
4. Nếu PIN sai: tăng `wrongPIN`, kiểm tra `wrongPIN >= 3`.
   - Đủ 3 lần: nuốt thẻ → END.
   - Chưa đủ 3 lần: quay lại nhập PIN.
5. Nếu PIN đúng: chuyển sang bước nhập số tiền.
6. Tại bước nhập tiền, kiểm tra yêu cầu Cancel. Nếu hủy: nhả thẻ → END.
7. Kiểm tra số tiền có là bội số 50.000 VNĐ không. Nếu không, báo lỗi và quay lại nhập tiền.
8. Kiểm tra số tiền có nằm trong số dư khả dụng không: `inputMoney <= availableMoney - 50000`. Nếu không, báo lỗi và quay lại nhập tiền.
9. Kiểm tra ATM có đủ tiền mặt để chi trả không. Nếu không, báo “Hệ thống gián đoạn”, nhả thẻ → END.
10. Chỉ sau khi tất cả điều kiện đều hợp lệ mới cập nhật số dư tài khoản và tiền mặt ATM.
11. Nhả tiền, hỏi khách hàng có muốn in biên lai không.
12. Nếu YES: in biên lai. Nếu NO: bỏ qua.
13. Nhả thẻ → END.

## 5. Các điểm cần sửa trên sơ đồ hiện tại

| Vị trí/logic trong PDF | Vấn đề | Cách chỉnh |
|---|---|---|
| Nhánh PIN sai và `wrongPIN >= 3` | Trong sơ đồ, việc kiểm tra số lần sai có vẻ nằm trên đường đi sau nhánh PIN đúng. Nếu vậy, lần sai thứ ba chưa bị xử lý ngay. | Sau mỗi lần PIN sai, tăng biến rồi kiểm tra giới hạn ngay lập tức. |
| Kiểm tra `availableMoney > 50000` | Chỉ xác nhận tài khoản còn hơn mức tối thiểu, không xác nhận số tiền yêu cầu có rút được hay không. | Dùng `inputMoney <= availableMoney - 50000`. |
| Cancel nằm sau kiểm tra bội số | Người dùng có thể không hủy được nếu số tiền nhập không hợp lệ. | Đặt kiểm tra Cancel ngay tại bước nhập tiền, trước các kiểm tra hợp lệ khác. |
| Nhánh lỗi số tiền | Cần bảo đảm quay về đúng bước nhập số tiền, không quay về bước trừ tiền hoặc nhả tiền. | Loop-back về `Input Money`. |
| Nhánh ATM không đủ tiền | Phải kết thúc an toàn, không quay lại nhập tiền theo yêu cầu đề bài. | Báo “Hệ thống gián đoạn” → nhả thẻ → END. |
| Cập nhật số dư và tiền ATM | Không được đặt trên bất kỳ nhánh quay lại nào. | Chỉ cập nhật sau khi PIN, số tiền, số dư và tiền ATM đều hợp lệ. |
| Case 3 | Bảng hiện tại vừa ghi Cancel vừa tiếp tục kiểm tra số tiền, nên chưa chứng minh được hủy giao dịch. | Dừng ngay tại Cancel → nhả thẻ → END; không trừ tiền, không nhả tiền. |

## 6. Nguyên tắc tránh lỗi lặp vô hạn và trừ tiền nhiều lần

- Vòng lặp PIN có giới hạn: mỗi lần PIN sai phải tăng `wrongPIN`; khi `wrongPIN >= 3` phải đi đến nhánh nuốt thẻ và END.
- Vòng lặp nhập tiền không giới hạn số lần thử theo đề bài, nhưng luôn có lối thoát Cancel.
- Các lỗi số tiền hoặc số dư chỉ quay lại bước nhập tiền.
- Không có đường loop-back nào từ bước cập nhật số dư, nhả tiền hoặc in biên lai.
- Việc trừ tiền chỉ xảy ra một lần, sau khi toàn bộ điều kiện được thông qua.

## 7. Câu hỏi cần xác nhận với Product Owner

Đề bài nói ATM “hết tiền mặt”, trong khi sơ đồ và bảng kiểm thử dùng phép so sánh `inputMoney > systemAvailability`. Cần xác nhận quy tắc là:
- ATM phải có đủ tiền để chi trả đúng số tiền khách yêu cầu; hay
- Chỉ cần ATM còn một lượng tiền mặt lớn hơn 0.

Trong tài liệu kiểm thử này, sử dụng cách hiểu thứ nhất: `systemAvailability >= inputMoney`.
