# BÀI 1 - LAB 8: ĐIỀU KHIỂN ĐÈN HẬU THUNDERBIRD (`carFSM`)

> **Học phần:** Thiết kế số & Vi xử lý | **Kit:** Terasic DE10-Lite (`10M50DAF484C7G`)  
> **Tài liệu tham chiếu:** `References/Lab8_Finite State Machine_continue.pdf` (Mục 1)

## 1. Đề bài & Đặc tả kỹ thuật
Thiết kế Moore FSM `carFSM` điều khiển 6 đèn hậu (`la, lb, lc, ra, rb, rc`) theo hai tín hiệu `left`, `right`.
- Khi kích hoạt rẽ trái (`left=1, right=0`): sáng lần lượt `la -> la,lb -> la,lb,lc -> tắt hết 1 chu kỳ`.
- Khi kích hoạt rẽ phải (`left=0, right=1`): sáng lần lượt `ra -> ra,rb -> ra,rb,rc -> tắt hết 1 chu kỳ`.
- Một khi đã vào trình tự sáng đèn, phải chạy hết trình tự kể cả khi input bị hủy giữa chừng.

## 2. Phân tích tư duy & Thiết kế
- Cần **7 trạng thái**: `IDLE (000000)`, `L1 (100000)`, `L2 (110000)`, `L3 (111000)`, `R1 (000100)`, `R2 (000110)`, `R3 (000111)`.
- Không thể nhảy trực tiếp từ `L3` sang `L1`/`R1` dù `left`/`right` đang bật; bắt buộc qua `IDLE` 1 chu kỳ để tất cả đèn tắt trước khi bắt đầu trình tự mới.

## 3. Kiến trúc mạch & Sơ đồ khối
```mermaid
stateDiagram-v2
    [*] --> IDLE : reset
    IDLE --> IDLE : left==right
    IDLE --> L1 : left=1, right=0
    L1 --> L2
    L2 --> L3
    L3 --> IDLE
    IDLE --> R1 : left=0, right=1
    R1 --> R2
    R2 --> R3
    R3 --> IDLE
```

## 4. Chi tiết mã nguồn & Kiểm thử
- **RTL:** `carFSM.sv` | **Testbench:** `carFSM_tb.sv` | **Vectors:** `testVectors.txt`
- Testbench chạy khớp 100% chuỗi 13 bước trong `testVectors.txt` của đề bài.

## 5. Cạm bẫy sống còn
- Cho phép `L3` nhảy thẳng sang `L1` khi `left=1` là **sai đề**: phải qua `IDLE` (tắt hết 1 chu kỳ).

## 6. Checklist 8 bước thực hành
1. Mở `Lab_8/Bai_1/carFSM.qpf`, chạy ModelSim (`ALL PASSED`).
2. Kiểm tra Pin Planner (`SW[3:0]`, `LEDR[5:0]`), Compile (`Ctrl+L`), nạp `.sof`.

## 7. Kịch bản thực nghiệm trên kit DE10-Lite
- Reset (`SW2=1->0`). Bật `SW0=1` (`left`), tạo 4 cạnh lên `SW1`: quan sát `LEDR3 -> LEDR[4:3] -> LEDR[5:3] -> Tắt hết`.
- Tương tự bật `SW3=1` (`right`): quan sát `LEDR2 -> LEDR[2:1] -> LEDR[2:0] -> Tắt hết`.
