# TechBank ATM – Flowchart

```mermaid
flowchart TD
    A([START]) --> B[/Khách hàng đưa thẻ vào/]
    B --> C[Khởi tạo wrongPIN = 0]
    C --> D[/Khách hàng nhập PIN/]
    D --> E{inputPIN == systemPIN?}
    E -- YES --> F[/Nhập số tiền muốn rút<br/>Có thể bấm HỦY/]
    E -- NO --> G[wrongPIN = wrongPIN + 1]
    G --> H{wrongPIN >= 3?}
    H -- YES --> I[/Nuốt thẻ/]
    I --> Z([END])
    H -- NO --> D

    F --> J{Khách hàng bấm HỦY?}
    J -- YES --> K[/Nhả thẻ/]
    K --> Z
    J -- NO --> L{inputMoney % 50.000 == 0?}
    L -- NO --> M[/Thông báo lỗi: số tiền phải là bội số 50.000/]
    M --> F
    L -- YES --> N{inputMoney <= availableMoney - 50.000?}
    N -- NO --> O[/Thông báo: không đủ số dư khả dụng/]
    O --> F
    N -- YES --> P{systemAvailability >= inputMoney?}
    P -- NO --> Q[/Thông báo "Hệ thống gián đoạn"/]
    Q --> R[/Nhả thẻ/]
    R --> Z
    P -- YES --> S[ Cập nhật số dư và tiền mặt ATM ]
    S --> T[/Nhả tiền cho khách hàng/]
    T --> U{Khách hàng muốn in biên lai?}
    U -- YES --> V[In biên lai]
    U -- NO --> W[/Nhả thẻ/]
    V --> W
    W --> Z
```

## Quy ước

- Mỗi lần PIN sai: tăng `wrongPIN`, sau đó kiểm tra giới hạn ngay.
- Cancel được kiểm tra ngay tại bước nhập tiền, trước các điều kiện hợp lệ khác.
- Sai bội số hoặc không đủ số dư: báo lỗi và quay lại nhập tiền.
- ATM không đủ tiền chi trả: báo gián đoạn, nhả thẻ và kết thúc.
- Chỉ cập nhật số dư/tiền mặt sau khi tất cả điều kiện hợp lệ.
