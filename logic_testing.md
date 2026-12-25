# TechBank ATM – Static Testing / Trace Table

## 1. Quy ước kiểm thử

- `systemPIN = "1234"`.
- `minimumBalance = 50.000 VNĐ`.
- Tiền trong ATM được biểu diễn bằng `systemAvailability`.
- Giao dịch chỉ cập nhật số dư và tiền ATM sau khi tất cả điều kiện hợp lệ.
- Khi khách hàng hủy tại bước nhập tiền: nhả thẻ và kết thúc ngay; không cập nhật số dư, không nhả tiền.
- `inputMoney` phải là bội số của 50.000 VNĐ.

## 2. Case 1 – Happy Path

**Mục tiêu:** PIN đúng ngay lần đầu; số dư và tiền ATM đủ; giao dịch thành công.

**Dữ liệu đầu vào**

| Biến | Giá trị |
|---|---:|
| `systemPIN` | `"1234"` |
| PIN nhập | `"1234"` |
| `wrongPIN` ban đầu | `0` |
| `availableMoney` ban đầu | 10.000.000 VNĐ |
| `systemAvailability` ban đầu | 50.000.000 VNĐ |
| `inputMoney` | 2.000.000 VNĐ |
| `cancel` | `false` |
| `printBill` | `false` |

**Trace Table**

| Bước | Khối/điều kiện | Đánh giá | Kết quả |
|---:|---|---|---|
| 1 | START / Insert Card | — | Nhận thẻ |
| 2 | Khởi tạo `wrongPIN = 0` | — | Sẵn sàng xác thực |
| 3 | Input PIN | `"1234"` | Nhận PIN |
| 4 | `inputPIN == systemPIN?` | YES | PIN hợp lệ |
| 5 | Input Money / Cancel? | `cancel = false` | Tiếp tục |
| 6 | `inputMoney % 50000 == 0?` | `0` → YES | Số tiền hợp lệ |
| 7 | `inputMoney <= availableMoney - 50000?` | 2.000.000 <= 9.950.000 → YES | Đủ số dư khả dụng |
| 8 | `systemAvailability >= inputMoney?` | 50.000.000 >= 2.000.000 → YES | ATM đủ tiền |
| 9 | Cập nhật số dư | 10.000.000 - 2.000.000 | 8.000.000 VNĐ |
| 10 | Cập nhật tiền ATM | 50.000.000 - 2.000.000 | 48.000.000 VNĐ |
| 11 | Cash out | — | Nhả 2.000.000 VNĐ |
| 12 | `printBill == true?` | NO | Không in biên lai |
| 13 | Return Card → END | — | Nhả thẻ, kết thúc |

**Kết quả mong đợi:** Thành công. Số dư còn 8.000.000 VNĐ; ATM còn 48.000.000 VNĐ; khách nhận 2.000.000 VNĐ và không in biên lai.

## 3. Case 2 – Loop Test

**Mục tiêu:** PIN sai hai lần, lần thứ ba đúng; số tiền đầu tiên không phải bội số 50.000 VNĐ; khách nhập lại số tiền hợp lệ.

**Dữ liệu đầu vào**

| Biến | Giá trị |
|---|---:|
| `systemPIN` | `"1234"` |
| PIN lần 1 | `"1111"` |
| PIN lần 2 | `"2222"` |
| PIN lần 3 | `"1234"` |
| `availableMoney` ban đầu | 10.000.000 VNĐ |
| `systemAvailability` ban đầu | 50.000.000 VNĐ |
| Số tiền lần 1 | 135.000 VNĐ |
| Số tiền lần 2 | 100.000 VNĐ |
| `cancel` | `false` |
| `printBill` | `false` |

**Trace Table**

| Bước | Khối/điều kiện | Đánh giá | Kết quả |
|---:|---|---|---|
| 1 | START / Insert Card | — | Nhận thẻ |
| 2 | Khởi tạo `wrongPIN = 0` | — | Sẵn sàng xác thực |
| 3 | Input PIN lần 1 | `"1111"` | Nhận PIN |
| 4 | `inputPIN == systemPIN?` | NO | PIN sai |
| 5 | `wrongPIN = wrongPIN + 1` | 0 + 1 = 1 | Đếm 1 lần sai |
| 6 | `wrongPIN >= 3?` | 1 >= 3 → NO | Quay lại nhập PIN |
| 7 | Input PIN lần 2 | `"2222"` | Nhận PIN |
| 8 | `inputPIN == systemPIN?` | NO | PIN sai |
| 9 | `wrongPIN = wrongPIN + 1` | 1 + 1 = 2 | Đếm 2 lần sai |
| 10 | `wrongPIN >= 3?` | 2 >= 3 → NO | Quay lại nhập PIN |
| 11 | Input PIN lần 3 | `"1234"` | Nhận PIN |
| 12 | `inputPIN == systemPIN?` | YES | PIN hợp lệ |
| 13 | Input Money / Cancel? | `cancel = false` | Tiếp tục |
| 14 | Nhập số tiền lần 1 | 135.000 VNĐ | Nhận số tiền |
| 15 | `inputMoney % 50000 == 0?` | 135.000 % 50.000 = 35.000 → NO | Không hợp lệ |
| 16 | Display Error | — | Báo số tiền phải là bội số 50.000 VNĐ |
| 17 | Loop về Input Money | — | Nhập lại, không thay đổi số dư |
| 18 | Nhập số tiền lần 2 | 100.000 VNĐ | Nhận số tiền |
| 19 | `cancel == true?` | NO | Tiếp tục |
| 20 | `inputMoney % 50000 == 0?` | 100.000 % 50.000 = 0 → YES | Số tiền hợp lệ |
| 21 | `inputMoney <= availableMoney - 50000?` | 100.000 <= 9.950.000 → YES | Đủ số dư |
| 22 | `systemAvailability >= inputMoney?` | 50.000.000 >= 100.000 → YES | ATM đủ tiền |
| 23 | Cập nhật số dư | 10.000.000 - 100.000 | 9.900.000 VNĐ |
| 24 | Cập nhật tiền ATM | 50.000.000 - 100.000 | 49.900.000 VNĐ |
| 25 | Cash out | — | Nhả 100.000 VNĐ |
| 26 | `printBill == true?` | NO | Không in biên lai |
| 27 | Return Card → END | — | Nhả thẻ, kết thúc |

**Kết quả mong đợi:** Thành công. Hai lần PIN sai không làm nuốt thẻ; lần thứ ba đúng được tiếp tục. Số tiền 135.000 VNĐ bị từ chối và hệ thống cho nhập lại. Giao dịch 100.000 VNĐ thành công. Số dư còn 9.900.000 VNĐ; ATM còn 49.900.000 VNĐ.

**Lưu ý:** 135.000 chia cho 50.000 dư 35.000, không phải 35.000 chia cho 50.000 bằng 0. Bảng đã ghi phép tính theo dạng số dư để tránh nhầm lẫn.

## 4. Case 3 – Edge Case: Hủy khi đang nhập tiền

**Mục tiêu:** Xác nhận khách hàng luôn có thể hủy ngay tại bước nhập tiền, kể cả khi đang nhập một số tiền chưa hợp lệ.

**Dữ liệu đầu vào**

| Biến | Giá trị |
|---|---:|
| `systemPIN` | `"1234"` |
| PIN nhập | `"1234"` |
| `wrongPIN` ban đầu | `0` |
| `availableMoney` ban đầu | 10.000.000 VNĐ |
| `systemAvailability` ban đầu | 50.000.000 VNĐ |
| Số tiền đang nhập | 135.000 VNĐ (chưa xác nhận) |
| `cancel` | `true` |

**Trace Table**

| Bước | Khối/điều kiện | Đánh giá | Kết quả |
|---:|---|---|---|
| 1 | START / Insert Card | — | Nhận thẻ |
| 2 | Khởi tạo `wrongPIN = 0` | — | Sẵn sàng xác thực |
| 3 | Input PIN | `"1234"` | Nhận PIN |
| 4 | `inputPIN == systemPIN?` | YES | PIN hợp lệ |
| 5 | Input Money | Đang nhập 135.000 VNĐ | Chưa xác nhận giao dịch |
| 6 | `cancel == true?` | YES | Khách hàng yêu cầu hủy |
| 7 | Return Card | — | Nhả thẻ |
| 8 | END | — | Kết thúc giao dịch |

**Kết quả mong đợi:** Giao dịch bị hủy ngay. Không kiểm tra tính chia hết của số tiền đang nhập; không trừ tiền tài khoản; không trừ tiền ATM; không nhả tiền.

## 5. Kiểm thử bổ sung các điểm biên

| ID | Tình huống | Kết quả mong đợi |
|---|---|---|
| TC04 | PIN sai cả 3 lần | Sau lần sai thứ ba, `wrongPIN = 3`; nuốt thẻ và END ngay. Không cho nhập PIN lần thứ tư. |
| TC05 | Số dư 150.000 VNĐ, yêu cầu rút 100.000 VNĐ | Không đủ vì phải giữ lại 50.000 VNĐ? Thực tế 100.000 <= 150.000 - 50.000, nên được phép rút; số dư còn 50.000 VNĐ. |
| TC06 | Số dư 100.000 VNĐ, yêu cầu rút 100.000 VNĐ | Bị từ chối vì 100.000 > 100.000 - 50.000; quay lại nhập tiền. |
| TC07 | ATM có 50.000 VNĐ, khách yêu cầu 100.000 VNĐ | Không đủ tiền ATM; báo “Hệ thống gián đoạn”, nhả thẻ và END. |
| TC08 | Khách nhập sai bội số 10 lần rồi bấm Cancel | Mỗi lần sai đều báo lỗi và quay lại nhập tiền; khi Cancel được bấm, nhả thẻ và END. |
| TC09 | Rút thành công và chọn in biên lai | In biên lai, sau đó nhả thẻ và END. |
| TC10 | Rút thành công và không in biên lai | Bỏ qua in biên lai, sau đó nhả thẻ và END. |

## 6. Kết luận kiểm thử

Ba kịch bản chính bao phủ luồng thành công, vòng lặp nhập PIN/nhập tiền và hủy giao dịch. Các kiểm thử bổ sung tập trung vào giới hạn PIN, số dư tối thiểu, khả năng chi trả của ATM và hai nhánh in biên lai.

Điều kiện quan trọng để các kết quả trên đúng là Flowchart phải đặt kiểm tra Cancel tại bước nhập tiền và kiểm tra giới hạn PIN ngay sau mỗi lần PIN sai.
