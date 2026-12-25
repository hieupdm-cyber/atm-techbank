# TechBank ATM – Câu hỏi vấn đáp và gợi ý trả lời

Các câu trả lời được viết theo hướng ngắn gọn, dễ trình bày khi giảng viên chỉ vào từng khối trên Flowchart.

## 1. Vì sao cần biến `wrongPIN = 0`?

**Trả lời:** Em cần biến này để đếm số lần khách hàng nhập sai PIN. Biến được khởi tạo bằng 0 khi bắt đầu phiên giao dịch và chỉ tăng 1 sau mỗi lần nhập sai. Nhờ đó hệ thống kiểm soát được giới hạn tối đa 3 lần.

## 2. Nếu khách hàng nhập sai PIN lần thứ ba thì luồng đi như thế nào?

**Trả lời:** Sau khi PIN sai, hệ thống tăng `wrongPIN` lên 1 rồi kiểm tra `wrongPIN >= 3`. Nếu YES, hệ thống nuốt thẻ và đi đến END. Nếu NO, hệ thống quay lại bước nhập PIN. Vì kiểm tra ngay sau mỗi lần sai nên khách hàng không có cơ hội nhập lần thứ tư.

## 3. Nếu đổi điều kiện `wrongPIN == 3` thành `wrongPIN < 3`, phải đảo hai nhánh YES/NO như thế nào?

**Trả lời:** Với điều kiện `wrongPIN == 3`, nhánh YES dẫn đến nuốt thẻ, nhánh NO cho nhập lại PIN. Nếu đổi thành `wrongPIN < 3`, ý nghĩa điều kiện bị đảo: YES phải quay lại nhập PIN; NO phải dẫn đến nuốt thẻ và END. Em phải đổi hướng hai mũi tên tương ứng.

## 4. Nếu khách hàng nhập sai PIN liên tục 10 lần thì sao?

**Trả lời:** Theo quy tắc, hệ thống không cho phép đến lần thứ tư. Sau lần sai thứ ba, biến bằng 3 và nhánh `wrongPIN >= 3` dẫn đến nuốt thẻ và END. Vì vậy không tồn tại vòng lặp cho phép nhập sai 10 lần.

## 5. Nếu khách hàng nhập sai bội số 50.000 VNĐ liên tục 10 lần thì sao? Có thoát được không?

**Trả lời:** Vòng lặp nhập tiền không giới hạn số lần theo yêu cầu đề bài. Mỗi lần số tiền không phải bội số 50.000, hệ thống báo lỗi và quay lại nhập tiền. Tuy nhiên khách hàng luôn có quyền bấm Cancel tại bước này. Khi Cancel được chọn, hệ thống nhả thẻ và kết thúc. Vì vậy vòng lặp có điều kiện thoát rõ ràng.

## 6. Tại sao phải kiểm tra Cancel trước khi kiểm tra bội số tiền?

**Trả lời:** Vì đề bài quy định khách hàng luôn có quyền hủy tại bước nhập tiền. Nếu kiểm tra bội số trước, khách hàng có thể bị mắc trong vòng lặp nhập số tiền không hợp lệ mà không hủy được. Do đó em đặt kiểm tra Cancel ngay tại bước nhập tiền, trước các kiểm tra hợp lệ khác.

## 7. Vì sao điều kiện số dư phải là `inputMoney <= availableMoney - 50000`?

**Trả lời:** Vì ngân hàng yêu cầu tài khoản phải giữ lại tối thiểu 50.000 VNĐ sau khi rút. Em lấy số dư hiện tại trừ mức tối thiểu để xác định số dư khả dụng. Số tiền khách yêu cầu không được lớn hơn phần khả dụng này.

## 8. Nếu số dư là 150.000 VNĐ và khách muốn rút 100.000 VNĐ thì sao?

**Trả lời:** Số dư khả dụng là 150.000 - 50.000 = 100.000 VNĐ. Vì số tiền yêu cầu bằng đúng số dư khả dụng nên được phép rút. Sau giao dịch tài khoản còn 50.000 VNĐ.

## 9. Nếu số dư là 100.000 VNĐ và khách muốn rút 100.000 VNĐ thì sao?

**Trả lời:** Số dư khả dụng chỉ là 50.000 VNĐ. Yêu cầu rút 100.000 VNĐ vượt quá số dư khả dụng nên bị từ chối, hệ thống báo lỗi và quay lại bước nhập tiền.

## 10. Tại sao kiểm tra số dư khách hàng trước tiền mặt ATM? Nếu đổi thứ tự có tối ưu hơn không?

**Trả lời:** Kiểm tra số dư khách hàng trước giúp loại bỏ sớm yêu cầu mà tài khoản không đủ khả năng chi trả, tránh kiểm tra tài nguyên ATM không cần thiết. Nếu đổi thứ tự, hệ thống có thể kiểm tra ATM trước và kết thúc giao dịch do ATM thiếu tiền, dù tài khoản khách cũng không đủ số dư. Về mặt logic, hai điều kiện độc lập nên có thể đổi thứ tự nếu vẫn giữ đúng các nhánh xử lý; thứ tự hiện tại ưu tiên xác thực khả năng tài chính của khách trước.

## 11. Nếu ATM không đủ tiền để trả khách thì sao?

**Trả lời:** Hệ thống hiển thị “Hệ thống gián đoạn”, nhả thẻ và đi đến END. Không trừ tiền tài khoản và không nhả tiền. Trong sơ đồ em dùng điều kiện `systemAvailability >= inputMoney` để xác định ATM có đủ tiền chi trả số tiền yêu cầu hay không.

## 12. Vì sao không trừ tiền ngay sau khi khách nhập số tiền?

**Trả lời:** Vì số tiền còn phải vượt qua các kiểm tra về bội số, số dư khả dụng và tiền mặt ATM. Nếu trừ tiền trước khi kiểm tra xong, giao dịch thất bại có thể làm sai lệch số dư. Em chỉ cập nhật số dư sau khi tất cả điều kiện đều hợp lệ.

## 13. Làm sao tránh việc khách bị trừ tiền nhiều lần do vòng lặp?

**Trả lời:** Các vòng lặp chỉ quay lại bước nhập PIN hoặc nhập số tiền. Khối cập nhật số dư và tiền mặt ATM nằm sau tất cả các bước kiểm tra và không có mũi tên quay ngược về các bước kiểm tra. Vì vậy một giao dịch chỉ đi qua bước trừ tiền một lần.

## 14. Tại sao cần cập nhật cả `availableMoney` và `systemAvailability`?

**Trả lời:** `availableMoney` đại diện cho số dư tài khoản khách hàng, còn `systemAvailability` đại diện cho tiền mặt còn trong ATM. Khi rút thành công, cả hai đều giảm đúng bằng số tiền đã nhả.

## 15. Nếu khách không muốn in biên lai thì sao?

**Trả lời:** Điều kiện `printBill == true` có hai nhánh. YES thì in biên lai; NO thì bỏ qua. Cả hai nhánh đều hội tụ về bước nhả thẻ rồi END.

## 16. Một Flowchart không có nhánh cụt cần đáp ứng điều gì?

**Trả lời:** Mỗi khối quyết định phải có đủ hai nhánh YES và NO. Mọi nhánh phải dẫn đến một bước xử lý tiếp theo, quay lại một bước hợp lệ hoặc đi đến END. Không được để mũi tên dừng giữa chừng.

## 17. Vì sao vòng lặp nhập tiền không bị xem là Infinite Loop?

**Trả lời:** Vòng lặp này có thể lặp nhiều lần nếu khách liên tục nhập số tiền không hợp lệ, nhưng người dùng luôn có thể chọn Cancel. Cancel dẫn đến nhả thẻ và END, nên có điều kiện thoát rõ ràng. Đây là vòng lặp có lối thoát do người dùng điều khiển.

## 18. Nếu đổi vị trí kiểm tra số dư và kiểm tra ATM, kết quả có thay đổi không?

**Trả lời:** Nếu hai điều kiện được giữ nguyên và mỗi nhánh vẫn xử lý đúng, kết quả cuối cùng của một giao dịch hợp lệ không thay đổi. Tuy nhiên thứ tự kiểm tra ảnh hưởng đến thông báo mà khách nhận được khi đồng thời không đủ số dư và ATM không đủ tiền. Vì vậy cần thống nhất thứ tự nghiệp vụ với Product Owner.

## 19. Tại sao Case 3 không được đi tiếp đến kiểm tra bội số?

**Trả lời:** Vì khi khách bấm Cancel, giao dịch đã có yêu cầu kết thúc. Hệ thống phải nhả thẻ và END ngay. Nếu tiếp tục kiểm tra số tiền, điều đó có nghĩa nút Cancel không có tác dụng đúng như yêu cầu.

## 20. Điểm quan trọng nhất để chứng minh Flowchart đúng là gì?

**Trả lời:** Em cần chứng minh được ba nhóm luồng: xác thực PIN có giới hạn 3 lần; nhập tiền có thể lặp nhưng luôn có Cancel để thoát; và chỉ khi mọi điều kiện tài chính, tiền mặt đều hợp lệ thì hệ thống mới trừ tiền và nhả tiền. Tất cả các nhánh đều phải kết thúc an toàn.
