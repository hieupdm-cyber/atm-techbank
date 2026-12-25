# TechBank ATM Flowchart

> Flowchart được chuyển từ `atm_flowchart.pdf` sang Mermaid để GitHub có thể hiển thị trực tiếp trong Markdown.
> Nội dung dưới đây mô phỏng các bước và nhánh thể hiện trong bản PDF gốc.

```mermaid
flowchart TD
    A([Begin]) --> B[/Insert Card/]
    B --> C[wrongPIN = 0]
    C --> D[/Input PIN/]
    D --> E{inputPIN == systemPIN?}

    E -- Yes --> F[/Input Money/]
    E -- No --> G[wrongPIN += 1]
    G --> H{wrongPIN >= 3?}
    H -- No --> D
    H -- Yes --> I[Hold Card]
    I --> Z([End])

    F --> J{cancel == true?}
    J -- Yes --> K[Return Card]
    K --> Z
    J -- No --> L{inputMoney % 50000 == 0?}

    L -- No --> M[/Display Error: Not a multiple of 50,000/]
    M -- Re-enter --> F
    L -- Yes --> N{inputMoney <= availableMoney - 50000?}

    N -- No --> O[/Display Error: Insufficient available balance/]
    O -- Re-enter --> F
    N -- Yes --> P{inputMoney <= systemAvailability?}

    P -- No --> Q[/Display "No service"/]
    Q --> R[Return Card]
    R --> Z

    P -- Yes --> S[availableMoney -= inputMoney\nsystemAvailability -= inputMoney]
    S --> T[/Cash out and ask for printBill/]
    T --> U{printBill == true?}
    U -- Yes --> V[Print Bill]
    V --> W[Return Card]
    U -- No --> W
    W --> Z
```

## Ghi chú

- Người dùng được nhập lại PIN nếu nhập sai nhưng chưa đạt giới hạn 3 lần.
- Khi nhập sai PIN đủ 3 lần, ATM giữ thẻ và kết thúc quy trình.
- Khi nhập tiền, người dùng có thể hủy giao dịch.
- Số tiền rút phải là bội số của 50.000.
- Số dư sau khi rút phải còn tối thiểu 50.000.
- ATM phải có đủ tiền mặt để thực hiện giao dịch.
- Nếu giao dịch thành công, hệ thống cập nhật số dư, trả tiền và hỏi người dùng có muốn in biên lai hay không.
